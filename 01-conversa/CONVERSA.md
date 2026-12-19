# Resumo da conversa (18/12/2026)

Resumo escrito pelo Claude. Não é a transcrição literal; as falas do usuário estão na ordem em que vieram.

## 1. De onde partiu

O usuário perguntou como usar os óculos da Meta no MacBook e se eles ensinam a programar. Conclusões:

- Os Ray-Ban Meta pareiam com o celular pelo app Meta AI, não com o Mac, e não ajudam a aprender programação.
- Óculos de tela (XREAL, Viture, Rokid) ligam por USB-C e servem de monitor virtual, mas não têm IA.
- O Halo, da Brilliant Labs, é aberto e voltado a desenvolvedores.

O usuário já programa e quer aprender conceitos específicos na hora, falando, com a IA vendo a tela. Exemplo dele: está usando um SDK e quer perguntar sobre um conceito em voz alta.

## 2. A ideia de voz

- Preocupação com gasto de tokens levou ao Whisper, que é aberto e gratuito.
- O usuário tem servidor próprio: o Whisper roda lá como serviço, a transcrição vai para um modelo aberto no mesmo servidor, e a resposta volta em texto.
- Perguntou se poderia ser extensão do Chrome e pediu busca por soluções abertas prontas.
- Achados: **Speaches** (servidor Whisper em Docker, API compatível com OpenAI) e **OpenWhispr** (app de ditado para desktop que aceita transcrição em servidor próprio).
- Restrição: o Mac está quase sem espaço. Depois o usuário foi mais longe: **nada fica no Mac**.

## 3. O que o usuário já tem

Três arquiteturas separadas:

| Camada | O que é | Onde roda | Custo |
|---|---|---|---|
| **ia-gateway** | FastAPI na frente do Ollama, com chaves e aliases por app; reforço na NVIDIA NIM; treino no Kaggle | VM `ia-local` (10.10.10.54, 16 vCPU, 32 GB, sem GPU) | Grátis |
| **Jhon IA** | Worker na Cloudflare com Workers AI; cliente Pi no terminal, com prefixos `/plan`, `/review`, `/code`, `/web`, `/forja` | Cloudflare + servidores Linux | Franquia grátis |
| **Forja** | Runner em Python que despacha para Anthropic Managed Agents | Runner no servidor; trabalho na Anthropic | Créditos |

Modelos no Ollama: gemma4:26b-a4b, gemma4:e4b, gpt-oss:20b, qwen3-coder:30b, qwen2.5:7b, qwen2.5:1.5b. Na NIM: qwen4-35b-a3b, nemotron-3-nano, kimi-k3.1-pro. No Kaggle: treino de OCR de despesas (`train-ocr-despesas-v1`, Qwen2.5-VL-7B com QLoRA).

O usuário disse que está cansado e não acha uma IA boa para juntar tudo. Enviou o export de outra conversa (repositório combinado Jhon IA + Forja, decisões D01–D12) e uma sugestão do Grok.

Comentários dele sobre cada camada:

- Forja, faixa paga: "tenho créditos para usar".
- Jhon IA na Cloudflare: "se o mercado oferece, ótimo".
- ia-gateway com modelos próprios: "preciso começar a ter as minhas".

## 4. Proposta do Claude

Manter as três camadas separadas, com pontos de ligação, em vez de fundir tudo:

- **Whisper (Speaches)** no servidor, atrás do ia-gateway, com chave própria e threads limitadas.
- **Prefixo `/local`** no Pi, que fala direto com o ia-gateway sem passar pela Cloudflare.
- **Alias `claude`** no ia-gateway para pergunta difícil, com teto de gasto.
- **Página de voz** servida pelo servidor e aberta no navegador (substituiu a ideia de app no Mac).

Em relação à sugestão do Grok: concordância nas três faixas explícitas e no `/local`; discordância em rodar Whisper pelo Ollama (o Ollama não faz isso) e em ter uma única porta de entrada literal.

Regras do desenho:

1. Dado sensível (reembolsos, notas, comprovantes) não sai do servidor.
2. O que é pago tem teto mensal e queda para o modelo local. Como o usuário tem créditos, o Claude pode ser padrão no uso pessoal, sem aprovação a cada chamada.
3. GPU própria só se o local virar gargalo.

## 5. A máquina

O usuário informou o servidor dedicado: Gold 40C/80T, turbo de 3,7 GHz, 128 GB de RAM, 2 TB NVMe, em SP1, com um IPv4 utilizável. O mapa foi refeito com tudo o que é próprio nesse servidor e o Mac só como tela (navegador e SSH).

**Em aberto:** o Claude assumiu que a VM `ia-local` roda dentro desse dedicado. O usuário ainda não confirmou. Se for isso, sobra máquina para aumentar a VM.

## 6. A skill

O usuário pediu uma skill de arquiteto pragmático que busque soluções prontas, com o Pi como terminal. Depois pediu que ela já cobrisse um projeto grande de cliente que envolve segurança. A versão atual está em `03-skill/SKILL.md`. O projeto do cliente ainda não foi descrito.

## 7. Pendências

- **Fase 0**: rotacionar as chaves coladas na outra conversa; publicar o repositório combinado no GitHub.
- **Fase 1**: subir o Speaches no servidor, atrás do ia-gateway.
- **Fase 2**: alias `claude` com teto; prefixo `/local` no Pi; página de voz.
- **Fase 3**: testar a Forja contra a API real da Anthropic; primeiro deploy do Worker pelo Wrangler.
- **Fase 4**: promover o modelo de OCR treinado para o Ollama e comparar com o conjunto de teste.
- Confirmar onde fica a VM `ia-local`.
- Descrever o projeto do cliente (dados, onde roda, exigências) para ajustar a skill.

## 8. Próximo passo combinado

O usuário vai passar este pacote pelo Grok, Gemini e Codex e voltar com os comentários.
