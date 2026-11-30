<!-- Escrito à mão em 29/11/2026 (fase 4 da destilação). Não é gerado. -->

# AGENTS.md — BolãoCalc CAIXA

> **Repositório PÚBLICO.** Nada aqui pode conter IP, hostname, caminho interno, usuário de SSH,
> chave ou dado de cliente. As regras internas da loja ficam fora deste repositório.

## O que é
PWA para calcular cotas de bolões da CAIXA: foto do comprovante → OCR por modelo de visão → valor
por cota. Tudo em `index.html` (HTML+CSS+JS), sem backend; publicado no GitHub Pages. A chave da API
é do usuário, configurada no ⚙️ e guardada no `localStorage` dele.

## Como conferir antes de publicar
```bash
python3 verificar_publicacao.py --local   # só disco, sem rede
python3 verificar_publicacao.py           # inclui os servidores
```
Ao publicar: subir a versão do `service-worker.js` (`bolaocalc-vNN`) e conferir o badge.
`index.html` é single-file: não quebrar o modo offline nem o `manifest.json`.

## Zona vermelha
- Nenhum segredo neste repo; nenhuma chave de API em código, README ou exemplo.
- Não colar IP/hostname/caminho interno/usuário SSH em código, README, issue ou commit.
- Comprovante de cliente não entra em commit, issue ou exemplo.

## Regras de trabalho (do dono)
- Antes de editar, mover ou apagar arquivo: mostrar o diff e esperar o OK do Marcelo.
- Fechar cada mensagem com **"Terminei"**; se não acabou, dizer.
- Git: ramo `feat/...`, caminho explícito, trailer `Agent: ferramenta/modelo`; nunca `git add -A`
  nem commit no `main`.
- A cópia que a loja serve é publicada por outro repositório; não prometer publicação na loja a
  partir daqui.
