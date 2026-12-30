<div align="center">

# Eder Gasparassi

**Desenvolvedor Full-stack · PHP & Laravel · Arquitetura de Software**

<p>
  <a href="https://gasparassi.pages.dev"><img src="https://img.shields.io/badge/Portfólio-gasparassi.pages.dev-1f2937?style=for-the-badge&logo=cloudflarepages&logoColor=white" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/elias-eder-gasparassi/"><img src="https://img.shields.io/badge/LinkedIn-Eder%20Gasparassi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:gasparassi@gmail.com"><img src="https://img.shields.io/badge/E--mail-Contato-B91C1C?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
</p>

</div>

---

### Sobre

Desenvolvedor **full-stack especializado em PHP e Laravel**, dedicado à construção de aplicações robustas, seguras e escaláveis. Atuo desde a modelagem de dados até a entrega em produção, com atenção especial a **arquitetura limpa, princípios SOLID, testes automatizados e boas práticas de segurança**.

Tenho experiência sólida no desenvolvimento de **plataformas SaaS multi-tenant**, APIs RESTful, microsserviços, painéis administrativos e integrações com serviços de terceiros. Atuo do back-end ao front-end moderno, com vivência em conteinerização de ambientes.

📚 Atualmente cursando **Pós-graduação em Desenvolvimento Web** no **IFSULDEMINAS**.

---

### Competências

<table>
  <tr>
    <td valign="top" width="50%">
      <b>Back-end</b>
      <ul>
        <li>APIs RESTful e microsserviços</li>
        <li>Arquitetura multi-tenant (isolamento por <code>tenant_id</code>, cache e filas por cliente)</li>
        <li>Autenticação com Sanctum, PASETO e controle de acesso</li>
        <li>Filas, jobs e processamento assíncrono (Horizon)</li>
        <li>Comunicação em tempo real com WebSockets (Laravel Reverb)</li>
        <li>Webhooks, gateways de pagamento e integrações fiscais (NFS-e)</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <b>Front-end</b>
      <ul>
        <li>Aplicações SPA com Vue 3 e Pinia</li>
        <li>Interfaces com Angular e TypeScript</li>
        <li>Layouts responsivos com Bootstrap</li>
        <li>Páginas renderizadas no servidor com Blade</li>
        <li>Atualização em tempo real com Laravel Echo</li>
        <li>Gráficos com Chart.js e build com Vite</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top" colspan="2">
      <b>Engenharia &amp; Qualidade</b>
      <ul>
        <li>Design Patterns, SOLID, Repository e Service Layer</li>
        <li>Testes automatizados com PHPUnit</li>
        <li>Análise estática (PHPStan) e padronização (Pint, PSR-12)</li>
        <li>Modelagem de bancos relacionais e otimização de consultas</li>
        <li>CI/CD com GitHub Actions</li>
        <li>Ambientes conteinerizados com Docker e Nginx</li>
      </ul>
    </td>
  </tr>
</table>

---

### Tecnologias

<div align="center">

**Linguagens**

<p><img src="assets/languages.svg" alt="Linguagens" /></p>

**Frameworks &amp; Bibliotecas**

<p>
<img src="https://skillicons.dev/icons?i=laravel,vue,angular,nodejs,bootstrap,vite&theme=dark" alt="Frameworks" />
<br/>
<img src="https://img.shields.io/badge/Filament-FDAE4B?style=flat-square&logo=laravel&logoColor=white" alt="Filament" />
<img src="https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logo=vue.js&logoColor=black" alt="Pinia" />
<img src="https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square&logo=php&logoColor=white" alt="PHPUnit" />
</p>

**Bancos de Dados &amp; Cache**

<p><img src="https://skillicons.dev/icons?i=mysql,postgres,sqlite,redis&theme=dark" alt="Bancos de dados" /></p>

**DevOps &amp; Ferramentas**

<p><img src="https://skillicons.dev/icons?i=docker,nginx,linux,git,github,githubactions,vscode&theme=dark" alt="DevOps" /></p>

</div>

---

### Projetos em destaque

| Projeto | Descrição | Stack |
|---|---|---|
| **Clinitran Exames v2** · [demo](https://clinitran-v2.pages.dev/) | Site institucional de clínica de trânsito com 6 páginas, simulador "Qual exame eu preciso?", filtro e busca de serviços e FAQ. Inclui versão em Laravel, sem JavaScript no site público e com painel administrativo para o cliente editar cores, textos, slides, serviços, FAQ e dados de contato. Trabalho final do Módulo I da pós (IFSULDEMINAS). | Laravel 13 · Filament 5 · Blade · SQLite · Bootstrap 5.3 · JavaScript · PHPUnit · Cloudflare Pages |
| [**Clinitran Exames**](https://github.com/gasparassi/clinitran) · [demo](https://gasparassi.github.io/clinitran/) | Primeira versão do site, com formulário de contato persistido e área administrativa; deploy estático automatizado no GitHub Pages. | PHP 8.2 · PDO/SQLite · Composer (PSR-4) · phpdotenv · Bootstrap 5.3 · JavaScript · Pint · GitHub Actions |
| [**ToDo App**](https://github.com/gasparassi/todo-app) | Lista de tarefas com filtros por situação, barra de progresso e tema claro/escuro. Ambiente cliente/servidor em quatro contêineres, orquestrado com Docker Compose: proxy reverso Nginx, front-end estático, API REST em PHP-FPM e banco MySQL com volume persistente. Projeto da pós (IFSULDEMINAS). | Docker Compose · Nginx · PHP 8.5 (FPM, PDO) · MySQL 8.1 · JavaScript · Bootstrap 5.3 |
| **AuraLoc** | Plataforma SaaS multi-tenant (tenant por subdomínio, isolamento por `tenant_id` com chaves estrangeiras compostas) para gestão de imóveis por temporada e mensal: proprietários, inquilinos e locações com controle de conflito de datas, receitas e despesas com rateio por período, reformas, prestadores, inventário e documentos. Dashboard financeiro, alertas de vencimento (IPTU, condomínio, garantias) e relatórios de faturamento × meta e ROI em PDF e Excel. CPF/CNPJ criptografados e dados pessoais mascarados nos logs (LGPD). CI com testes em SQLite e MySQL, testes de navegador e cobertura mínima de 90% nas linhas alteradas. | Laravel 13 · PHP 8.5 · MySQL 8.4 · S3 · Blade · Bootstrap 5 · Chart.js · Vite · Docker · PHPUnit · Laravel Dusk · Vitest · PHPStan · Rector · GitHub Actions |
| **Real-time Chat** | Aplicação de mensagens em tempo real baseada em WebSockets. | Laravel Reverb · Echo · Vue |
| **Auth with PASETO** | API com autenticação via tokens PASETO, alternativa mais segura ao JWT. | Laravel · PASETO |
| **Admin Panel Boilerplate** | Base para painéis administrativos SPA com gerenciamento de estado. | Laravel · Vue 3 · Pinia |
| **MS Addresses** | Microsserviço de endereços desacoplado e conteinerizado. | Laravel · Docker · Nginx |
| **Vehicles Tracking** | Sistema de rastreamento e gestão de veículos. | Laravel · MySQL |

---

### Estatísticas

<div align="center">

<img width="100%" src="./profile-summary-card-output/github_dark/0-profile-details.svg" alt="Contribuições no GitHub" />
<img width="49%" src="./profile-summary-card-output/github_dark/3-stats.svg" alt="Estatísticas do GitHub" />
<img width="49%" src="./profile-summary-card-output/github_dark/2-most-commit-language.svg" alt="Linguagens mais usadas" />

</div>

---

<div align="center">

<sub>Aberto a oportunidades, parcerias e projetos desafiadores.</sub>

</div>
