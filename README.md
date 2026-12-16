# LMS Platform Showcase — Multi-Tenant Architecture, OpenAPI 3.0.3 & AppSec Suite

[![CI - LMS Platform Showcase](https://github.com/msouzza/lms-platform-showcase/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/msouzza/lms-platform-showcase/actions/workflows/ci-cd.yml)
![PHP 8.2](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MySQL 8.0](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![OpenAPI 3.0.3](https://img.shields.io/badge/OpenAPI-3.0.3-6BA539?logo=openapiinitiative&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-14_Suites-6E9F18?logo=vitest&logoColor=white)
![PHPUnit AppSec](https://img.shields.io/badge/PHPUnit-Unit_%7C_Regression_%7C_AppSec-36648B)

Clean-room **multi-tenant Learning Management System (LMS)** reference architecture built with **PHP 8.2**, **Vanilla JavaScript**, and **MySQL 8.0**, engineered around a **full-stack automated testing pyramid**, **OpenAPI 3.0.3 contract enforcement**, **OWASP-aligned AppSec regression checks**, and **GitHub Actions CI**.

> **Portfolio & Sanitization Notice:** This repository is a sanitized engineering showcase of a multi-tenant LMS architecture. Proprietary educational content, production credentials, and commercial brand identifiers have been replaced with neutral fixtures (`lmsshowcase.com` / `lms_showcase_db`) so every unit, integration, contract, and security test executes deterministically in CI.

---

## System Architecture & Defense-in-Depth Boundaries

```mermaid
flowchart LR
    Client["Browser UI & Study Engine<br/>(14 Vitest + JSDOM Suites)"]
    Edge["Origin & Host Guard<br/>(DomainSecurityValidator)"]
    Auth["SSO Session & Tenant Scope<br/>(HttpOnly Cookie + escola_id)"]
    API["REST API & OpenAPI 3.0.3<br/>(SwaggerContractTest)"]
    Core["Integrity & Containment Layer<br/>(ScoreCalculator · JsonSecurityEscaper · LFI Guard)"]
    DB[("MySQL 8.0 InnoDB<br/>Multi-Tenant Schema")]

    Client -->|"HTTPS + PHPSESSID"| Edge
    Edge -->|"Anchored Regex CORS"| Auth
    Auth -->|"Authenticated Tenant Context"| API
    API -->|"Validated Payload"| Core
    Core -->|"Parameterized PDO (EMULATE_PREPARES=false)"| DB
```

---

## OWASP Top 10 × Automated AppSec Verification Matrix

Every push to `main` executes `tests/Security/SecurityBaselineTest.php`, `tests/Unit/ServicesUnitTest.php`, and `tests/Integration/SwaggerContractTest.php` against a live PHP 8.2 server and MySQL 8.0 service container:

| OWASP Category | Threat Vector Tested | Defense Mechanism Implemented | Automated Verification (`PHPUnit`) |
| :--- | :--- | :--- | :--- |
| **A01:2021 — Broken Access Control (IDOR)** | Authenticated User B attempting to read or delete User A's private annotations, exam results, or answer keys by ID manipulation | Mandatory server-side `aluno_id` and `escola_id` ownership binding on all `SELECT`/`DELETE` queries | `SecurityBaselineTest::testIdorEmApiAnotacoesImpedeAlunoBDeLerOuExcluirAnotacaoDoAlunoA`<br/>`SecurityBaselineTest::testIdorEmVerCorrecaoImpedeAlunoBDeVerGabaritoDoAlunoA`<br/>`SecurityBaselineTest::testIsolamentoDeResultadosIndividualEmMeusResultados` |
| **A01:2021 — Broken Access Control (Auth & Static Leak)** | Unauthenticated HTTP calls to REST endpoints or direct URL access to protected `components/` HTML materials | Session authentication guard (`401`/`403`) across APIs + `.htaccess` / router static asset blocking | `SecurityBaselineTest::testApisRejeitamRequisicoesSemAutenticacao`<br/>`SecurityBaselineTest::testApiAnotacoesRejeitaAcessoSemAutenticacao`<br/>`SecurityBaselineTest::testConteudoPagoEmComponentsNaoDeveSerAcessivelDiretamenteSemLogin` |
| **A01 / A03 — Path Traversal & LFI** | Crafted `../../libs/config.php` or `../../../../etc/passwd` payloads in `ver_resumo.php`, `ver_quiz.php`, and `ver_simulado.php` | Strict `components/` base-directory containment and path canonicalization before inclusion | `SecurityBaselineTest::testDirectoryTraversalEmVerResumoEhBloqueado`<br/>`SecurityBaselineTest::testVerQuizDeveRestringirApenasArquivosDaPastaComponents`<br/>`SecurityBaselineTest::testTentativaDePathTraversalEmVerQuizEVerSimuladoEhBloqueada` |
| **A03:2021 — Injection (Stored XSS)** | Persisting `</script><script>alert(1)</script>` inside JSON study-planner configuration to break out of inline `<script>` context | Context-aware JSON serialization via `JsonSecurityEscaper` + prepared PDO statements (`ATTR_EMULATE_PREPARES = false`) | `SecurityBaselineTest::testOrgEstudosNaoDevePermitirStoredXssViaConfigOrg`<br/>`ServicesUnitTest` |
| **A04:2021 — Insecure Design (Score Tampering)** | Client tampering with exam or quiz payloads (`nota: 9999.99` / `5000.00`) to corrupt rankings and averages | Authoritative server-side score recalculation (`ScoreCalculator`) from raw question counts, discarding client-submitted totals | `SecurityBaselineTest::testSalvarSimuladoNaoDeveAceitarNotaAcimaDe100EnviadaPeloCliente`<br/>`SecurityBaselineTest::testSalvarQuizTambemRecalculaNotaNoServidorContraAdulteracao` |
| **A05:2021 — Security Misconfiguration (CORS & Contract Drift)** | Substring-bypass origins (`https://evil-lmsshowcase.com.attacker.org`) or undocumented endpoints missing `401`/`403` schemas | Anchored domain regex (`DomainSecurityValidator`) + automated OpenAPI 3.0.3 schema/file/auth verification | `SecurityBaselineTest::testCorsNaoDevePermitirDominioFalsoComSubstringMatch`<br/>`SwaggerContractTest::testDocumentedEndpointsExistInCodebase`<br/>`SwaggerContractTest::testContractUnauthenticatedAccessMatchesSpec` |

---

## Full-Stack Automated Testing Pyramid

| Layer | Runner / Tooling | Scope Covered | CI Stage |
| :--- | :--- | :--- | :--- |
| **1. Static Syntax Gate** | `php -l` (`tests/ci/lint.php`) | Zero syntax errors across all PHP entrypoints, services, and test suites | `lint-and-frontend` |
| **2. Frontend Unit & DOM** | `Vitest` + `JSDOM` (`14 suites`) | Dashboard flows, spaced-repetition planner (`orgEstudos`), highlights/annotations, flashcards, mock exams, TAF fitness scoring, auth/reset flows | `lint-and-frontend` |
| **3. Backend Pure Unit** | `PHPUnit 10.5` (`Unit`) | `DomainSecurityValidator`, `JsonSecurityEscaper`, `ScoreCalculator`, `TafEvaluator` | `automated-tests` |
| **4. Multi-Tenant Integration** | `PHPUnit 10.5` + `MySQL 8.0` (`Regression`) | End-to-end HTTP login, cross-tenant school isolation, session lifecycle, progress persistence, ranking calculations | `automated-tests` |
| **5. AppSec Baseline** | `PHPUnit 10.5` (`SecurityAudit`) | IDOR, LFI/Path Traversal, Stored XSS, score anti-tampering, CORS bypass, static content protection | `automated-tests` |
| **6. OpenAPI 3.0.3 Contract** | `SwaggerContractTest` (`docs/api/openapi.json`) | Valid OpenAPI 3.x JSON, physical route-to-file mapping, Swagger UI wiring, mandatory `401`/`403` security definitions | `automated-tests` |

---

## Project Structure

```text
├── api/                         # REST API endpoints (exams, quizzes, annotations, TAF)
├── components/                  # Sanitized sample learning content & annotation engine
├── docs/api/                    # OpenAPI 3.0.3 spec (openapi.json) & Swagger UI (index.html)
├── src/Services/                # DomainSecurityValidator, JsonSecurityEscaper, ScoreCalculator, TafEvaluator
├── teste_fisico/                # Physical fitness (TAF) evaluation module
├── tests/
│   ├── Frontend/                # 14 Vitest + JSDOM test suites
│   ├── Unit/                    # PHPUnit pure service unit tests
│   ├── Integration/             # Multi-tenant Regression & SwaggerContractTest
│   ├── Security/                # OWASP AppSec baseline suite (SecurityBaselineTest)
│   ├── Support/                 # Isolated HTTP test client with cookie jar
│   ├── fixtures/                # MySQL 8.0 test schema & multi-tenant seeds
│   ├── ci/                      # PHP linter, built-in server router & CI bootstrap
│   └── run_all.js               # Unified cross-platform test orchestrator
└── .github/workflows/ci-cd.yml  # Two-stage GitHub Actions CI pipeline (Ubuntu + MySQL 8.0)
```

---

## Running Locally

### Prerequisites
- **PHP 8.2+** (`pdo_mysql`, `curl`, `mbstring`, `json`) + **Composer**
- **Node.js 20+** and **npm**
- **MySQL 8.0** (for full integration, regression, and AppSec suites)

```bash
# 1. Install dependencies
npm install
composer install

# 2. Run static lint + 14 Vitest frontend suites
php tests/ci/lint.php
npx vitest run

# 3. Run PHPUnit suites (Unit, Regression, SecurityAudit) & OpenAPI Contract check
vendor/bin/phpunit --testsuite Unit
vendor/bin/phpunit --testsuite Regression
vendor/bin/phpunit --testsuite SecurityAudit
php tests/run_tests.php contract
```

To inspect the interactive **OpenAPI 3.0.3 Swagger UI**, run `php -S 127.0.0.1:8089` and open `http://127.0.0.1:8089/docs/api/`.

---

## Copyright & Portfolio Notice

**Copyright © 2026 Mateus Souza. All Rights Reserved.**

Published strictly as a **technical architecture, QA, and AppSec portfolio showcase** for engineering review and evaluation. No commercial or redistribution license is granted without explicit written authorization from the author.
