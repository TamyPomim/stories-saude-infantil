# Stories Saúde Infantil (@dra.tamirys_pomim)

Artes dos stories da Dra. Tamirys Pomim e o que já está agendado.
A Dra. Tamirys deu autonomia a Claude para publicar os stories dela (19/12/2026).

## Como a publicação funciona
- As artes ficam em `artes/` (JPEG 1080×1920). O link público de cada uma é
  `https://raw.githubusercontent.com/TamyPomim/stories-saude-infantil/main/artes/<arquivo>.jpg`
- Uma tarefa agendada no claude.ai (com o conector Windsor.ai) publica no horário certo usando
  `instagram_create_story`, conta Instagram `17841401420247296`.
- A conexão não permite figurinhas (enquete, link, caixinha, contagem). Esses stories a Dra. Tamirys posta pelo app,
  com lembrete no Google Agenda.

## Já agendado
| Data | Story | Arte | Tarefa |
|---|---|---|---|
| 25/12/2026 10h | Feliz Natal | artes/2026-12-25-natal.jpg | trig_01649TaHrUdytTcsHhEhiti5 |
| 31/12/2026 18h | Feliz 2027 | artes/2027-01-01-ano-novo.jpg | trig_01M7eBW4UWGTr4AAudnCaZBr |

## Lembretes
- `Stories Saude Infantil 2027.ics`: 84 lembretes (Natal 2026 + ano de 2027), para importar no Google Agenda.

## Fontes
- `fontes/index.html`: plano anual de 2027 (também publicado como artifact "Programação de stories 2027").
- `fontes/*.html` + `base.css`: modelos das artes (renderizar em 1080×1920 com Playwright).
- `fontes/venda/`: 5 artes de venda dos cardápios de lancheira (fevereiro). Usam figurinhas: postagem manual.
- Identidade: fundo #F2D6DA, rosa #C55274, vinho #974D69, card #FCF5F6, fonte Montserrat.

## Próximos passos
1. Conectar o Google Agenda (pedido pela Dra. Tamirys) e criar os lembretes direto na agenda.
2. Criar as artes de 2027 sem figurinha, começando por janeiro, e agendar cada publicação.
