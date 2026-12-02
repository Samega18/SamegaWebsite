# Plano — Reposicionamento do site: Fullstack Sênior + Engenheiro de IA

Fonte da verdade: `Curriculo_SamuelMarques_Dev.pdf` (versão atual).
Regra: alteração **cirúrgica** — só conteúdo em `index.html`, reutilizando
estruturas e classes CSS que já existem. Zero CSS novo, zero JS novo, zero
asset novo.

## Diagnóstico — o que está desalinhado hoje

| Local | Problema |
|---|---|
| `<title>` / `<head>` | Só "Samuel Marques". Sem `meta description`, sem Open Graph, sem dados estruturados. |
| Avatar lateral | "Desenvolvimento Fullstack **e Gestão de Projetos**"; stack antiga (Java/Spring/DBs). |
| H1 do hero | "**Gerente de Projetos** e Desenvolvedor Fullstack". |
| About (texto) | "**liderando equipes multidisciplinares e gerenciando cronogramas**"; "5 anos"; sem IA. |
| Cards de serviço | Card "**Gerente e Consultor de Projetos**" e card "**Design feito com base no cliente**" (Figma/Illustrator) — perfil de gestor/designer freelancer. |
| Cards de serviço | "Ajudo **meus clientes**..." / "Transformo projetos bagunçados..." — voz de consultor/dono. |
| Experiências | Bloco comentado "**CEO** / Startup de Desenvolvimento de Sistemas" ainda no HTML. |
| Experiências | Milos listada como "2020 - ATUAL" (CV: encerrou em 2025) e descrita como "**gerenciamento estratégico... supervisão de equipes**". |
| Experiências | **DevelCode ausente** (empresa atual, 2025→). |
| Experiências | "Desenvolvedor e **Consultor de Projetos** — UNIFACISA" não consta no CV atual. |
| Formação | "Scrum Fundamentals" reforça o eixo de gestão; não consta no CV atual. |
| Portfólio | Só projetos de 2020-2022. Faltam **Máquina ISP, CDIC (CNBB), Carteiras Eclesiais, IBULL**. |
| Skills | Não existe seção de stack — o CV tem 10 categorias de competência. |
| **Bug** | Download CV do About aponta para `/Curriculo_SamuelMarques.pdf` — **arquivo não existe**. |
| **Bug** | Ambos os links de CV usam caminho absoluto `/...` — quebra no GitHub Pages (`/SamegaWebsite/`). |
| **Bug** | `admin_email` do form: `samuelmarquessrpc@` (falta um `s`) ≠ email real. |
| **Bug** | CTA "Entrar em Contato" é link interno `#contact` com `target="_blank"`. |
| **Bug** | Localização no Contato com `href="#0"` (sem link). |
| **Bug** | `alt="Image description"` em todas as imagens do portfólio. |

## Tarefas

- [x] Ler site, CSS, JS e currículo; mapear estruturas reutilizáveis
- [x] Confirmar que animações usam seletor por classe (adicionar/remover item é seguro)
- [x] Escrever este plano
- [x] `<head>`: título, description, Open Graph, Twitter Card, JSON-LD `Person`
- [x] Avatar lateral: especialização e stack
- [x] Hero: H1, subtítulo e correção do link do CV
- [x] Portfólio: novo bloco "Ecossistemas em produção" (Máquina ISP, CDIC, Carteiras Eclesiais, IBULL)
- [x] Portfólio: descrições da galeria com foco em engenharia
- [x] About: H2, métricas, 2 parágrafos do resumo/diferenciais, idiomas, link do CV
- [x] Cards: serviços de gestor/designer → 4 especialidades técnicas
- [x] Resumo: formação enxuta + DevelCode e Milos conforme CV; remover CEO e Consultor
- [x] Resumo: novo bloco "Stack técnica" em 4 categorias com tags
- [x] Contato: textos, email do form, link de localização
- [x] Mover markup removido para `others/old_sections.html` (reversível)
- [x] Validar HTML (tags balanceadas), links internos e assets referenciados
- [x] Revisar o diff

## Decisões tomadas (e custo de estarem erradas)

1. **Galeria mantém os 4 projetos antigos** (Progus, Gestadia, BoaAula, Partilhar).
   Progus e Gestadia ganharam a stack real que o CV atribui à Milos. BoaAula e
   Partilhar ficaram com descrição factual enxuta — **sem inventar stack**, já
   que o CV não os cita. "Partilhar Store" foi reescrito como trabalho de
   desenvolvimento, não como negócio próprio.
   *Custo se errado:* são projetos de 2020-2022; se o objetivo é só mostrar o
   presente, basta apagar as duas `<figure>` (ficam preservadas em
   `others/old_sections.html`).

2. **Novos projetos entraram como `resume-lines` (texto), não na galeria.**
   Não existe imagem de Máquina ISP, CDIC, Carteiras Eclesiais ou IBULL em
   `img/myworks/`, e usar arte genérica do template num portfólio seria pior.
   *Custo se errado:* ao conseguir os prints, cada um vira uma `<figure>` na
   galeria com 6 linhas de markup.

3. **SENAI (Técnico em Eletroeletrônica) foi mantido; Scrum Fundamentals saiu.**
   Scrum é o item que mais puxa para "gerente de projetos"; o técnico é
   formação real e não compete com o posicionamento.
   *Custo se errado:* uma linha a remover.

4. **Nenhum fato novo foi inventado.** Todo número e toda tecnologia vêm do CV.
   "6+ anos" = 2020 → 2026. "4 agentes" = os bots Financeiro, Retenção,
   Comercial e Suporte descritos no CV.

5. **Email mantido como `samuelmarquesssrpc@outlook.com`** (o do CV atual),
   corrigindo o typo do campo oculto do formulário.
   *Custo se errado:* se o email preferido for outro, é um `sed` em 5 pontos.

## Correções do dono (2026-12-02, após a primeira versão)

O currículo descreve o CDIC como um ecossistema e eu quebrei errado em
itens irmãos; o dono corrigiu. Ajustes aplicados:

- [x] **Carteiras Eclesiais é parte do CDIC**, não um projeto separado.
      Os dois itens viraram um: "Ecossistema CDIC — Plataforma Nacional de
      Dados", com o app citado na descrição junto de CDIC-BR, Hotsite e
      Portal de Consultas.
- [x] **CDIC e IBULL foram concluídos em 2026** — as datas saíram de
      "2025 - ATUAL" para "2025 - 2026". Só o Máquina ISP segue em
      andamento.
- [x] **São 12+ agentes orquestrados**, não 4. Os quatro nomes do currículo
      (Financeiro, Retenção, Comercial, Suporte) são as frentes que eles
      cobrem, não a contagem. O contador do "Sobre mim" foi para "12+" e a
      descrição do Máquina ISP passou a dizer "mais de 12 agentes
      especialistas autônomos — cobrindo Financeiro, Retenção, Comercial e
      Suporte".
- [x] **"Projetos atuais" virou "Projetos recentes"** — com dois dos três
      concluídos, o título anterior deixou de ser verdadeiro.
