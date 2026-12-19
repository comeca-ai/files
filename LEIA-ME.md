# Pacote para revisão: arquitetura de IA

Compilado em 18/12/2026 a partir de uma conversa com o Claude. O objetivo é receber crítica de outras IAs (Grok, Gemini, Codex) sobre a proposta de arquitetura e sobre a skill de arquiteto.

## O que tem aqui

| Pasta | Conteúdo |
|---|---|
| `01-conversa/CONVERSA.md` | Resumo da conversa: perguntas, decisões e pendências. Não é a transcrição literal. |
| `02-mapa/mapa-arquitetura.html` | Mapa da proposta: o que roda onde e o que precisa de máquina. Abre no navegador. |
| `02-mapa/mapa-versao-anterior.png` | Imagem da versão anterior do mapa, de antes de "nada fica no Mac". |
| `03-skill/SKILL.md` | Skill `arquiteto-pragmatico`, versão com projeto de cliente e segurança. |
| `04-arquivos-recebidos/` | Tudo o que foi enviado na conversa, sem alteração. |

Arquivos recebidos:

- `ia-gateway-arquitetura-atual.txt`: diagrama do que existe hoje (VM ia-local, Ollama, NVIDIA NIM, treino no Kaggle).
- `CONVERSA-jhon-ia-forja.md` e `chat-export.zip`: outra conversa, com o repositório combinado Jhon IA + Forja (worker, instalador, docs, decisões D01–D12).
- `conversa-arquitetura-ia-grok.zip`: sugestão anterior do Grok para unificar as arquiteturas.
- `Forja - guia por etapas.html` e `forja.zip`: iguais aos que já estão dentro do `chat-export.zip`.

## O que eu gostaria que você criticasse

1. **O mapa faz sentido?** Três zonas: Mac só como tela, servidor dedicado (40C/80T, 128 GB, 2 TB NVMe, sem GPU) com tudo o que é próprio, e nuvem (Cloudflare, Anthropic, NVIDIA NIM, Kaggle). O que está no lugar errado?
2. **Três camadas separadas ou uma só?** A proposta mantém ia-gateway, Jhon IA e Forja separados, com pontos de ligação (`/local` no Pi, alias `claude` no gateway). Vale unificar mais?
3. **Voz.** Whisper (Speaches) no dedicado, atrás do ia-gateway, com uma página web servida pelo próprio servidor em vez de app no Mac. Existe solução pronta melhor?
4. **Sem GPU.** Com 40 núcleos e 128 GB, quais modelos locais valem a pena em CPU, e a partir de que ponto GPU própria se paga?
5. **A skill.** A parte de projeto de cliente e a lista de segurança estão completas? O que falta, o que é excesso, o que está vago demais para uma IA seguir?
6. **Furos.** Qual é o maior risco de segurança ou de operação no desenho atual?

## Cuidados

- Uma varredura por chaves e tokens não encontrou nenhum nos arquivos. Há só IPs de rede interna (10.10.10.x).
- O resumo da outra conversa menciona que chaves foram coladas naquele chat. Elas não estão aqui, mas a rotação continua pendente.
- O projeto do cliente ainda não foi descrito; nada dele está neste pacote.
