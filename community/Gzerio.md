#!/usr/bin/env python3
"""
Aplica uma label específica em todos os PRs abertos que ainda não a possuem.

Uso básico:

    export GITHUB_TOKEN="seu_personal_access_token"
    python label_prs.py --owner digitalinnovationone --repo dio-lab-open-source

Parâmetros úteis:
    --label "run dio workflow"   Label a ser aplicada nos PRs
    --delay 5                    Delay entre requisições (segundos)
    --dry-run                    Não altera nada, só mostra o que faria
"""

import argparse
import os
import sys
import time
from dataclasses import dataclass
from typing import Dict, Iterable, List

import requests


# ==========================
#  Configurações e modelos
# ==========================

@dataclass(frozen=True)
class GitHubConfig:
    """Configurações relacionadas ao GitHub e ao repositório."""
    owner: str
    repo: str
    token: str

    @property
    def base_url(self) -> str:
        return f"https://api.github.com/repos/{self.owner}/{self.repo}"

    @property
    def headers(self) -> Dict[str, str]:
        return {
            "Authorization": f"token {self.token}",
            "Accept": "application/vnd.github.v3+json",
            "User-Agent": "dio-lab-labeler-script/1.0",
        }


@dataclass(frozen=True)
class ScriptConfig:
    """Configurações específicas do script."""
    label_name: str
    delay_seconds: float = 10.0
    dry_run: bool = False


# ==========================
#  Cliente GitHub
# ==========================

class GitHubClient:
    """Encapsula chamadas à API do GitHub com tratamento de erros e paginação."""

    def __init__(self, gh_config: GitHubConfig):
        self.config = gh_config
        self.session = requests.Session()
        self.session.headers.update(self.config.headers)

    def _check_response(self, response: requests.Response, context: str) -> None:
        """Valida a resposta da API e exibe detalhes úteis em caso de erro."""
        try:
            response.raise_for_status()
        except requests.HTTPError as exc:
            rate_limit_remaining = response.headers.get("X-RateLimit-Remaining")
            rate_limit_reset = response.headers.get("X-RateLimit-Reset")

            print(f"[ERRO] Falha ao {context}. Status: {response.status_code}", file=sys.stderr)
            if rate_limit_remaining is not None:
                print(f"       Rate limit restante: {rate_limit_remaining}", file=sys.stderr)
            if rate_limit_reset is not None:
                print(f"       Rate limit reset em (epoch): {rate_limit_reset}", file=sys.stderr)

            # Tenta mostrar mensagem de erro da API, se houver
            try:
                payload = response.json()
                message = payload.get("message")
                if message:
                    print(f"       Mensagem da API: {message}", file=sys.stderr)
            except ValueError:
                pass

            raise exc

    def iter_open_prs(self, per_page: int = 100) -> Iterable[Dict]:
        """
        Itera sobre todos os PRs abertos do repositório, usando paginação.

        Retorna PRs do mais antigo para o mais novo (ordem cronológica),
        para manter comportamento próximo ao do script original.
        """
        page = 1
        all_prs: List[Dict] = []

        while True:
            url = f"{self.config.base_url}/pulls"
            params = {
                "state": "open",
                "per_page": per_page,
                "page": page,
            }

            try:
                response = self.session.get(url, params=params, timeout=30)
            except requests.RequestException as e:
                print(f"[ERRO] Erro de conexão ao buscar PRs (página {page}): {e}", file=sys.stderr)
                break

            self._check_response(response, f"buscar PRs (página {page})")
            prs = response.json()

            if not prs:
                break

            all_prs.extend(prs)

            if len(prs) < per_page:
                break

            page += 1

        # GitHub retorna em ordem do mais recente para o mais antigo.
        # Invertendo para processar do mais antigo para o mais recente.
        all_prs.reverse()
        print(f"[INFO] Recuperados {len(all_prs)} PRs abertos no total.")
        return all_prs

    def add_label_to_issue(self, issue_number: int, label: str) -> None:
        """
        Adiciona uma label a um issue/PR.

        No GitHub, PR também é tratado como "issue" na API de labels.
        """
        url = f"{self.config.base_url}/issues/{issue_number}/labels"
        payload = {"labels": [label]}

        try:
            response = self.session.post(url, json=payload, timeout=30)
        except requests.RequestException as e:
            print(f"[ERRO] Erro de conexão ao adicionar label ao PR #{issue_number}: {e}", file=sys.stderr)
            return

        self._check_response(response, f"adicionar label ao PR #{issue_number}")
        print(f"[OK] Label '{label}' adicionada ao PR #{issue_number} (status {response.status_code}).")


# ==========================
#  Lógica principal
# ==========================

def process_pull_requests(gh_client: GitHubClient, script_cfg: ScriptConfig) -> None:
    """Percorre todos os PRs abertos e adiciona a label quando necessário."""
    prs = list(gh_client.iter_open_prs())

    if not prs:
        print("[INFO] Nenhum PR aberto encontrado.")
        return

    for pr in prs:
        pr_number = pr.get("number")
        pr_title = pr.get("title", "<sem título>")
        labels = [label.get("name") for label in pr.get("labels", [])]

        print(f"\n[PR #{pr_number}] {pr_title}")
        print(f"Labels atuais: {labels or 'nenhuma'}")

        if script_cfg.label_name in labels:
            print(f"[SKIP] PR #{pr_number} já possui a label '{script_cfg.label_name}'. Pulando.")
            continue

        if script_cfg.dry_run:
            print(f"[DRY-RUN] Adicionaria a label '{script_cfg.label_name}' ao PR #{pr_number}.")
        else:
            gh_client.add_label_to_issue(pr_number, script_cfg.label_name)
            if script_cfg.delay_seconds > 0:
                print(f"[INFO] Aguardando {script_cfg.delay_seconds}s para evitar rate limit...")
                time.sleep(script_cfg.delay_seconds)


# ==========================
#  CLI / Entrada do script
# ==========================

def parse_args(argv: List[str]) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Adiciona automaticamente uma label em todos os PRs abertos de um repositório."
    )
    parser.add_argument(
        "--owner",
        default="digitalinnovationone",
        help="Dono do repositório (owner). Padrão: digitalinnovationone",
    )
    parser.add_argument(
        "--repo",
        default="dio-lab-open-source",
        help="Nome do repositório. Padrão: dio-lab-open-source",
    )
    parser.add_argument(
        "--label",
        default="run dio workflow",
        help="Nome da label a ser aplicada nos PRs. Padrão: 'run dio workflow'",
    )
    parser.add_argument(
        "--delay",
        type=float,
        default=10.0,
        help="Delay (em segundos) entre as requisições de modificação. Padrão: 10s",
    )
    parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Não aplica nenhuma mudança, apenas mostra o que seria feito.",
    )
    return parser.parse_args(argv)


def load_token_from_env() -> str:
    """Lê o token do GitHub da variável de ambiente GITHUB_TOKEN."""
    token = os.getenv("GITHUB_TOKEN")
    if not token:
        print(
            "[ERRO] Variável de ambiente GITHUB_TOKEN não definida.\n"
            "       Exemplo:\n"
            "           export GITHUB_TOKEN=\"seu_personal_access_token\"\n"
            "       Depois execute o script novamente.",
            file=sys.stderr,
        )
        sys.exit(1)
    return token


def main(argv: List[str] | None = None) -> None:
    args = parse_args(argv or sys.argv[1:])
    token = load_token_from_env()

    gh_config = GitHubConfig(owner=args.owner, repo=args.repo, token=token)
    script_cfg = ScriptConfig(
        label_name=args.label,
        delay_seconds=args.delay,
        dry_run=args.dry_run,
    )

    print(f"[INFO] Repositório: {gh_config.owner}/{gh_config.repo}")
    print(f"[INFO] Label alvo: '{script_cfg.label_name}'")
    print(f"[INFO] Delay entre requisições: {script_cfg.delay_seconds}s")
    print(f"[INFO] Modo dry-run: {'SIM' if script_cfg.dry_run else 'NÃO'}")

    client = GitHubClient(gh_config)
    process_pull_requests(client, script_cfg)


if __name__ == "__main__":
    main()
