<div align="center">

# Eder Gasparassi

**Desenvolvedor Back-end · PHP & Laravel · Arquitetura de Software**

<p>
  <a href="https://gasparassi.github.io"><img src="https://img.shields.io/badge/Portfólio-gasparassi.github.io-1f2937?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/elias-eder-gasparassi/"><img src="https://img.shields.io/badge/LinkedIn-Eder%20Gasparassi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:gasparassi@gmail.com"><img src="https://img.shields.io/badge/E--mail-Contato-B91C1C?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
</p>

</div>

---

### Sobre

Desenvolvedor de software com foco em **back-end PHP e no ecossistema Laravel**, dedicado à construção de aplicações robustas, seguras e escaláveis. Atuo desde a modelagem de dados até a entrega em produção, com atenção especial a **arquitetura limpa, princípios SOLID, testes automatizados e boas práticas de segurança**.

Tenho experiência sólida no desenvolvimento de **plataformas SaaS multi-tenant**, APIs RESTful, microsserviços, painéis administrativos e integrações com serviços de terceiros, além de vivência em front-end moderno e conteinerização de ambientes.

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
      <b>Engenharia &amp; Qualidade</b>
      <ul>
        <li>Design Patterns, SOLID, Repository e Service Layer</li>
        <li>Testes automatizados com PHPUnit e Pest</li>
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

<img src="https://skillicons.dev/icons?i=php,js,ts,python,dart,html,css&theme=dark" alt="Linguagens" />

**Frameworks &amp; Bibliotecas**

<img src="https://skillicons.dev/icons?i=laravel,vue,angular,react,nodejs,flutter,bootstrap,tailwind&theme=dark" alt="Frameworks" />

<br/>

<img src="https://img.shields.io/badge/Filament-FDAE4B?style=flat-square&logo=laravel&logoColor=white" alt="Filament" />
<img src="https://img.shields.io/badge/Livewire-FB70A9?style=flat-square&logo=livewire&logoColor=white" alt="Livewire" />
<img src="https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logo=vue.js&logoColor=black" alt="Pinia" />
<img src="https://img.shields.io/badge/Pest-F472B6?style=flat-square&logo=php&logoColor=white" alt="Pest" />
<img src="https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square&logo=php&logoColor=white" alt="PHPUnit" />

**Bancos de Dados &amp; Cache**

<img src="https://skillicons.dev/icons?i=mysql,postgres,sqlite,redis&theme=dark" alt="Bancos de dados" />

**DevOps &amp; Ferramentas**

<img src="https://skillicons.dev/icons?i=docker,nginx,linux,git,github,githubactions,vscode&theme=dark" alt="DevOps" />

</div>

---

### Projetos em destaque

| Projeto | Descrição | Stack |
|---|---|---|
| [**Clinitran Exames v2**](https://github.com/gasparassi/clinitran_v2) · [demo](https://gasparassi.github.io/clinitran_v2/) | Site institucional de clínica de trânsito com 6 páginas, simulador "Qual exame eu preciso?", filtro e busca de serviços e FAQ. Inclui versão em Laravel com painel administrativo para o cliente editar cores, textos, slides, serviços e FAQ. Trabalho final do Módulo I da pós (IFSULDEMINAS). | Laravel 13 · Filament 5 · Blade · SQLite · Bootstrap 5.3 · JavaScript |
| [**Clinitran Exames**](https://github.com/gasparassi/clinitran) · [demo](https://gasparassi.github.io/clinitran/) | Primeira versão do site, com formulário de contato persistido e área administrativa; deploy estático automatizado no GitHub Pages. | PHP 8.2 · PDO/SQLite · Composer (PSR-4) · phpdotenv · Bootstrap 5.3 · JavaScript · Pint · GitHub Actions |
| [**ToDo App**](https://github.com/gasparassi/todo-app) | Ambiente cliente/servidor orquestrado com Docker Compose: proxy reverso Nginx, API REST em PHP-FPM e MySQL. | Docker Compose · Nginx · PHP 8.5 (FPM, PDO) · MySQL 8 · JavaScript · Bootstrap |
| **AuraLoc** | Plataforma SaaS multi-tenant (tenant por subdomínio, isolamento por `tenant_id` com chaves estrangeiras compostas) para gestão de imóveis por temporada e mensal: proprietários, receitas e despesas com rateio por período, reformas, prestadores, inventário e documentos. Dashboard financeiro, alertas de vencimento (IPTU, condomínio, garantias) e relatórios de faturamento × meta e ROI em PDF e Excel. | Laravel 12 · PHP 8.4 · MySQL 8.4 · Redis · S3 · Blade · Bootstrap 5 · Chart.js · Vite · Docker · PHPUnit · PHPStan · GitHub Actions |
| **Real-time Chat** | Aplicação de mensagens em tempo real baseada em WebSockets. | Laravel Reverb · Echo · Vue |
| **Auth with PASETO** | API com autenticação via tokens PASETO, alternativa mais segura ao JWT. | Laravel · PASETO |
| **Admin Panel Boilerplate** | Base para painéis administrativos SPA com gerenciamento de estado. | Laravel · Vue 3 · Pinia |
| **MS Addresses** | Microsserviço de endereços desacoplado e conteinerizado. | Laravel · Docker · Nginx |
| **Vehicles Tracking** | Sistema de rastreamento e gestão de veículos. | Laravel · MySQL |

---

### Estatísticas

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=gasparassi&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true&locale=pt-br" alt="Estatísticas do GitHub" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=gasparassi&layout=compact&theme=github_dark&hide_border=true&langs_count=8&locale=pt-br" alt="Linguagens mais usadas" />

</div>

---

<div align="center">

<sub>Aberto a oportunidades, parcerias e projetos desafiadores.</sub>

</div>
