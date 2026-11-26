# Blackwall

**Plataforma de descoberta de eventos culturais.**

O Blackwall reúne, num único catálogo geolocalizado, a programação publicada em plataformas de ingresso e canais de casas e organizadores. O visitante escolhe um local, vê o que acontece no raio, filtra por cena e período, abre a ficha e segue para o canal oficial — a compra não passa pela plataforma.

<p align="center">
  <a href="https://blackwall.events"><strong>blackwall.events</strong></a>
  &nbsp;·&nbsp; beta público
</p>

> O Blackwall **não é bilheteria**. Preço, horário e disponibilidade na ficha podem estar desatualizados. A confirmação e a compra devem ser feitas no canal oficial do evento.

<p align="center">
  <img src="assets/01-home.png" alt="Página inicial do Blackwall — programação da semana" width="800" />
</p>

## Produto

O inventário cultural brasileiro está disperso: cada casa, festival e plataforma de ingresso publica no próprio canal. Quem busca o que fazer na cidade precisa cruzar vários sites, cartazes e aplicativos.

O Blackwall resolve a **descoberta**, não a operação de palco nem o checkout:

1. **Local** — cidade, endereço ou GPS; a preferência permanece no dispositivo.
2. **Proximidade** — eventos aprovados no raio, com distância e recorte de datas.
3. **Cena** — categorias do catálogo (shows, festas, exposições, etc.).
4. **Organizadores** — perfis públicos de casas e coletivos.
5. **Confirmação** — ficha com data, endereço, mapa e links oficiais.

| O Blackwall é | O Blackwall não é |
| --- | --- |
| Agregador de programação em **beta público** | Bilheteria ou intermediário de pagamento |
| Radar e catálogo de eventos | Rede social (feed, amigos, pessoas próximas) |
| Ponte para canais oficiais de ingresso | Fonte da verdade de preço ou horário |
| Produto independente em [blackwall.events](https://blackwall.events) | Aplicativo institucional de uma casa ou marca |

Não há planos pagos nesta fase. O visitante usa a vitrine sem cadastro.

<p align="center">
  <img src="assets/02-radar.png" alt="Radar no celular — mapa, raio e eventos próximos" width="360" />
  &nbsp;
  <img src="assets/03-mapa.png" alt="Radar no desktop — mapa satélite e lista no raio" width="520" />
</p>

## Funcionalidades

| Superfície | Função |
| --- | --- |
| **Início** | Programação da semana, destaques e atalho para o mapa |
| **Radar** (`/radar`) | Mapa centrado no visitante (satélite ou mapa), raio de 25 km, período e lista de eventos no raio. GPS ao vivo quando autorizado |
| **Catálogo** (`/explore`) | Busca textual, filtros por cena e período, visão em lista ou mapa |
| **Cenas** | Categorias do catálogo |
| **Coletivos** | Perfis públicos de casas e organizadores, com aviso quando o perfil foi criado automaticamente |
| **Ficha do evento** | Data, endereço, mini-mapa, classificação, links oficiais e metadados para busca (Open Graph, JSON-LD) |
| **Ajuda e legal** | FAQ, termos, privacidade (LGPD), política de conteúdo e dados de terceiros |

Autenticação no beta é **restrita a administradores**. Não há cadastro nem login para o público.

<p align="center">
  <img src="assets/04-ficha.png" alt="Ficha pública do evento" width="390" />
  &nbsp;
  <img src="assets/05-cenas.png" alt="Catálogo de cenas" width="390" />
</p>

<p align="center">
  <img src="assets/06-mobile.png" alt="Página inicial no celular" width="280" />
</p>

## Escopo do beta

O que **não** faz parte do produto neste ciclo — e está declarado na própria interface:

- Venda de ingressos, split ou taxa da plataforma
- Conta para o público geral (cadastro, login, perfil social)
- Publicação de eventos por promotores no aplicativo
- Feed, mensagens, amigos ou “pessoas próximas”
- Garantia de que preço e horário estão atualizados

Instituições listadas automaticamente (casas, SESC, coletivos) **não têm afiliação oficial** com o Blackwall. Remoção de perfil ou evento: [admin@blackwall.events](mailto:admin@blackwall.events), em até 48 horas úteis.

Estados vazios são intencionais: a vitrine não inventa programação.

## Arquitetura

Dois repositórios privados. Este repositório público contém apenas a vitrine (README e capturas).

```text
Fontes de ingresso
 Eventim · Ticketmaster · Sympla · Ingresse · Q2 · SESC
              │
              ▼
     Ingestão (jobs CLI + cron)
              │
              ▼
         PostgreSQL
              │
              ▼
      API REST (Hono)
              │
              ▼
     Aplicação web (Next.js)
```

A página **não** consulta a plataforma de ingresso a cada requisição. A ingestão materializa o catálogo; a API de leitura consulta o banco. Eventos só entram na vitrine depois de **aprovados**. Um administrador modera (aprovar / rejeitar / destacar) e gerencia as cenas.

O frontend não expõe BFF nem rotas internas de dados: toda leitura de domínio passa pela API. Localização do visitante fica no dispositivo; geocodificação e o catálogo passam pela API.

**Modelo de evento.** Um registro canônico pode agregar anúncios da mesma atração em várias plataformas (`EventSourceListing`). A autoridade do anúncio primário segue: Eventim → Ticketmaster → Sympla → Ingresse → Q2 → SESC.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Interface | Next.js (App Router), React, TypeScript, Tailwind CSS, Material UI, Leaflet |
| Dados no cliente | TanStack Query, Axios |
| API | Hono, Prisma, Zod |
| Persistência | PostgreSQL |
| Ingestão | Scripts CLI e cron no host |
| Entrega | VPS + Cloudflare |

Qualidade: TypeScript estrito, Vitest (frontend e API) e Playwright na interface. Analytics de vitrine somente com **opt-in** de cookies; sem pixels de marketing de terceiros.

## Identidade visual

Tema escuro, wordmark BLACKWALL com o **A** em rosa `#fd517a`, ciano `#4fd1c5` para dado tático (distância, pin, local) e tipografia Oxanium. A metáfora de produto é um **radar de programação** — neon só no estado ativo, legível, sem pastiche.

## Privacidade e conformidade

Páginas públicas vigentes: [Termos](https://blackwall.events/terms), [Privacidade](https://blackwall.events/privacy), [Política de conteúdo](https://blackwall.events/content-policy) e [Dados de terceiros](https://blackwall.events/third-party-data).

- Localização: preferência no dispositivo, não em conta.
- Cookies: essenciais por padrão; estatísticas apenas com consentimento.
- Contagens de acesso: agregadas, sem IP nem identificador persistido no servidor.
- LGPD: exportação e exclusão aplicam-se à conta autenticada (administradores, neste ciclo).

## Este repositório

Vitrine pública: apresentação do produto e capturas de tela. O código-fonte **não** está publicado neste ciclo.

**Produto:** [https://blackwall.events](https://blackwall.events)  
**Ajuda:** [https://blackwall.events/help](https://blackwall.events/help)  
**Contato:** [admin@blackwall.events](mailto:admin@blackwall.events)
