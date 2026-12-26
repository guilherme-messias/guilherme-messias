# 👋 Olá! Sou Guilherme Messias

<div align="center">

## Navegação

<a href="#sobre-mim">
  <img src="https://img.shields.io/badge/Sobre_mim-334155?style=flat-square" alt="Sobre mim" />
</a>
<a href="#atualmente">
  <img src="https://img.shields.io/badge/Atualmente-475569?style=flat-square" alt="Atualmente" />
</a>
<a href="#projetos-em-destaque">
  <img src="https://img.shields.io/badge/Projetos_em_destaque-1E293B?style=flat-square" alt="Projetos em destaque" />
</a>
<a href="#outros-projetos">
  <img src="https://img.shields.io/badge/Outros_projetos-64748B?style=flat-square" alt="Outros projetos" />
</a>
<a href="#tecnologias">
  <img src="https://img.shields.io/badge/Tecnologias-0F766E?style=flat-square" alt="Tecnologias" />
</a>
<a href="#atividade-no-github">
  <img src="https://img.shields.io/badge/Atividade_no_GitHub-1D4ED8?style=flat-square" alt="Atividade no GitHub" />
</a>
<a href="#vamos-construir-algo">
  <img src="https://img.shields.io/badge/Contato-9F1239?style=flat-square" alt="Contato" />
</a>

</div>

---

## Sobre mim

Gosto de entender como as coisas funcionam por baixo dos panos e transformar requisitos reais em aplicações bem estruturadas. Tenho experiência atuando de ponta a ponta: modelagem de banco de dados, construção de APIs, interfaces web, autenticação OAuth/JWT, integrações externas, testes automatizados e deploy.

No dia a dia, priorizo decisões que facilitem a manutenção e o "dia 2" do software — validação de regras de negócio, migrações versionadas, conteinerização com Docker e automação de fluxos.

---

## Atualmente

- **Estágio em Desenvolvimento de Software na Solution SA:** evolução e manutenção de sistemas voltados à automatização de fluxos de transferência veicular (`React`, `Groovy/Grails`, `MySQL`, `Git`).
- **Foco em back-end com Java:** construindo o **DevSnap**, uma aplicação de revisão espaçada para desenvolvedores (`Spring Boot`, `LangChain4j`, `Spring Security`, `PostgreSQL`, `Flyway`, `OpenAPI/Swagger`, `Testcontainers`, `Docker`).
- **Graduação:** cursando Ciência da Computação, com interesse em fundamentos (estruturas de dados, algoritmos, sistemas operacionais e arquitetura).

---

# Projetos em destaque

## 🎵 Lacrei.io

<div align="center">
  <img
    src="./assets/lacrei.gif"
    alt="Demonstração do Lacrei.io"
    width="800"
  />
</div>

### Transforme uma música em uma carta para o seu futuro.

Aplicação full stack que permite escolher uma música, escrever uma mensagem e definir uma data futura. No dia escolhido, o conteúdo é enviado por e-mail como uma cápsula do tempo musical.

A aplicação integra serviços externos para pesquisa e reprodução de músicas, autenticação de usuários, persistência de dados e agendamento automático dos envios.

**Destaques técnicos**

- Integração simultânea com MusicBrainz e Deezer
- Agendamento automático via Cron Jobs
- Autenticação OAuth
- Emails transacionais
- Modelagem relacional
- Persistência de dados

**Tecnologias**

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `NextAuth` `Resend` `Vercel Cron Jobs`

<p>
  <a href="https://lacrei-io.vercel.app">
    <img
      src="https://img.shields.io/badge/Acessar_aplicação-000000?style=flat-square&logo=vercel&logoColor=white"
      alt="Acessar Lacrei.io"
    />
  </a>

  <a href="https://github.com/guilherme-messias/lacrei.io">
    <img
      src="https://img.shields.io/badge/Ver_código-181717?style=flat-square&logo=github&logoColor=white"
      alt="Repositório Lacrei.io"
    />
  </a>
</p>

---

## 🧠 DevSnap

<div align="center">
  <img
    src="./assets/devsnap.gif"
    alt="Demonstração do DevSnap"
    width="800"
  />
</div>

### Transforme erros e soluções em conhecimento reutilizável.

Aplicação de revisão espaçada voltada para desenvolvedores. Permite registrar bugs, tentativas, soluções e aprendizados em episódios organizados por tecnologia.

O projeto possui modo de revisão focada, captura rápida de anotações, histórico de aprendizado e exportação dos registros em Markdown.

**Destaques técnicos**

- Frontend Angular com componentes standalone e Signals, em SPA sem SSR
- API REST em Java 21 com Spring Boot, Spring Web e Spring Security
- Persistência com PostgreSQL 17, Spring Data JPA e migrações Flyway
- Autenticação OAuth2 Resource Server com JWT HS256 e Argon2 para senhas
- Validação com Jakarta Bean Validation e DTOs em Java `record`
- Camada de IA com LangChain4j para rascunhos e resumos, com auditoria de uso
- Documentação OpenAPI com Springdoc (`/swagger-ui.html` e `/v3/api-docs`)
- Relacionamentos entre episódios, anotações e revisões
- Testes com JUnit 5, Mockito, Spring Boot Test e Testcontainers/PostgreSQL
- Arquitetura organizada em domínio, aplicação e infraestrutura
- Build com Spotless, Docker multi-stage e cache/rate limit por portas
- Estado persistente local no navegador limitado a UI e rascunhos

**Tecnologias**

`Angular` `TypeScript` `RxJS` `Signals` `Java 21` `Spring Boot` `Spring Security` `PostgreSQL 17` `Spring Data JPA` `Flyway` `LangChain4j` `JWT` `Argon2` `JUnit 5` `Mockito` `Testcontainers` `Docker` `Spotless`

<p>
 <a href="https://devsnap-5690.onrender.com/">
    <img
      src="https://img.shields.io/badge/Acessar_aplicação-000000?style=flat-square&logo=vercel&logoColor=white"
      alt="Acessar DevSnap"
    />
  </a>

  <a href="https://github.com/guilherme-messias/devsnap">
    <img
      src="https://img.shields.io/badge/Ver_código-181717?style=flat-square&logo=github&logoColor=white"
      alt="Repositório DevSnap"
    />
  </a>
</p>

---

## 🛒 PauseUp

<div align="center">
  <img
    src="./assets/pauseup.gif"
    alt="Demonstração do PauseUp"
    width="800"
  />
</div>

### Dê tempo para a decisão antes de realizar a compra.

Aplicação full stack voltada ao consumo consciente. O usuário registra uma intenção de compra, define um período de reflexão e revisita a decisão com mais contexto antes de comprar ou desistir.

O sistema possui autenticação, regras de negócio baseadas no estado da decisão, reagendamento de revisões e persistência individual dos dados.

**Destaques técnicos**

- CRUD completo
- Autenticação de usuários
- APIs REST
- Regras de negócio por status
- Modelagem relacional
- Validação de dados
- Testes automatizados
- Deploy em produção

**Tecnologias**

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `NextAuth` `Tailwind CSS` `Vitest`

<p>
  <a href="https://pause-up.vercel.app">
    <img
      src="https://img.shields.io/badge/Acessar_aplicação-000000?style=flat-square&logo=vercel&logoColor=white"
      alt="Acessar PauseUp"
    />
  </a>

  <a href="https://github.com/guilherme-messias/pause-up">
    <img
      src="https://img.shields.io/badge/Ver_código-181717?style=flat-square&logo=github&logoColor=white"
      alt="Repositório PauseUp"
    />
  </a>
</p>

---

# Outros projetos

### ✍️ FormataX

Ferramenta web para padronização e transformação de textos, com recursos de remoção de acentos, pontuação e capitalização.

`HTML` `CSS` `JavaScript` `GitHub Pages`

[Ver aplicação](https://guilherme-messias.github.io/formataX/) · [Ver repositório](https://github.com/guilherme-messias/formataX)

---

# Tecnologias

## Backend e APIs

<p>
  <img
    src="https://skillicons.dev/icons?i=java,spring,nodejs,express,nestjs"
    alt="Tecnologias de backend"
  />
</p>

## Desenvolvimento de interfaces

<p>
  <img
    src="https://skillicons.dev/icons?i=ts,react,angular,nextjs"
    alt="Tecnologias de frontend"
  />
</p>


## Dados e infraestrutura

<p>
  <img
    src="https://skillicons.dev/icons?i=postgres,mysql,prisma,docker"
    alt="Banco de dados e infraestrutura"
  />
</p>

## Testes e ferramentas

<p>
  <img
    src="https://skillicons.dev/icons?i=jest,vitest,cypress,git,github,figma"
    alt="Testes e ferramentas"
  />
</p>


---
 ## Atividade no GitHub

<table align="center">
  <tr>
    <td>
      <img
        src="https://github-stats-extended.vercel.app/api?username=guilherme-messias&show_icons=true&hide_border=true&rank_icon=github&hide_rank=true"
        alt="Estatísticas do GitHub de Guilherme Messias"
      />
    </td>
    <td>
      <img
        src="https://github-stats-extended.vercel.app/api/top-langs/?username=guilherme-messias&layout=compact&hide_border=true&langs_count=6"
        alt="Linguagens mais utilizadas nos repositórios"
      />
    </td>
  </tr>
</table>

---

<div align="center">

## Vamos construir algo?

Sempre aberto a oportunidades, projetos e conexões em **desenvolvimento**.

<a href="mailto:guilherme.messias.br@gmail.com">
  <img
    src="https://img.shields.io/badge/Enviar_email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"
    alt="Enviar email"
  />
</a>

<a href="https://linkedin.com/in/guilhermemessiasdev">
  <img
    src="https://img.shields.io/badge/Conectar_no_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"
    alt="Conectar no LinkedIn"
  />
</a>
</div>
