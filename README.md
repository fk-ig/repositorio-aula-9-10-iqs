# repositorio-aula-9-10-iqs

Projeto da disciplina de Gestão da Qualidade de Software. Começou nos testes unitários com JUnit 5 (aula 6) e foi evoluindo com Git Flow e GitHub Actions (aula 9) e CI/CD com qualidade automatizada (aula 10).

## O que tem no projeto

| Classe | O que faz |
|---|---|
| `Calculadora` | soma e divisão (lança `DivisaoPorZeroException` se o divisor for 0) |
| `UsuarioService` | valida senha com no mínimo 8 caracteres |
| `NotificacaoService` | valida o formato do email com regex e simula o envio (desafio da aula 9) |

Os testes ficam em `src/test/java/com/exemplo` e usam `@Test`, `@ParameterizedTest` (`@CsvSource`, `@MethodSource`, `@ValueSource`), `@Nested` e `assertAll`.

## Como rodar

Precisa do JDK 17 ou mais novo e do Maven.

```
git clone https://github.com/fk-ig/repositorio-aula-9-10-iqs.git
cd repositorio-aula-9-10-iqs
mvn clean test
```

Outros comandos:

```
mvn clean verify              # testes + regra de cobertura do JaCoCo (80%)
mvn checkstyle:check          # estilo de código
mvn javadoc:javadoc           # gera o Javadoc em target/site/apidocs
mvn verify -Pintegration-tests   # inclui testes de integração (classes *IT.java)
```

O relatório de cobertura fica em `target/site/jacoco/index.html`.

## Git Flow

| Branch | Para que serve |
|---|---|
| `main` | código em produção |
| `develop` | integração das features |
| `feature/*` | novas funcionalidades |
| `release/*` | preparação de versão |
| `hotfix/*` | correções urgentes |

Fluxo de uma feature:

```
git checkout develop
git pull origin develop
git checkout -b feature/login
git add .
git commit -m "Implementa validação de senha"
git push origin feature/login
```

Depois é só abrir o Pull Request da feature para a `develop`.

Hotfix (exercício da aula 9):

```
git checkout main
git checkout -b hotfix/header-null
git commit -am "Corrige header nulo"
```

## Pipelines (GitHub Actions)

| Arquivo | Quando roda | O que faz |
|---|---|---|
| `pr-validation.yml` | pull request | `mvn clean test` |
| `ci.yml` | push e pull request | build, Checkstyle, testes unitários e de integração em paralelo, SonarQube, OWASP Dependency-Check e deploy em staging (só na `main`) |
| `quality-gate.yml` | pull request | SonarQube esperando o Quality Gate (`sonar.qualitygate.wait=true`) |
| `javadoc.yml` | push na `main`/`develop` | gera o Javadoc e salva como artefato |

Também tem um `Jenkinsfile` com os estágios Build, Test e Deploy to Staging, e aviso no Slack quando falha. O estágio de deploy usa `Dockerfile` e `k8s/deployment.yaml`, que ainda não existem no projeto.

As configurações do GitHub e do SonarQube (secrets, branch protection, regras) estão em [docs/configuracao-github.md](docs/configuracao-github.md).

## Code review

Checklist usado nos Pull Requests:

- [ ] Funcionalidade implementada conforme os requisitos
- [ ] Código legível e com boas práticas
- [ ] Testes unitários e cobertura adequada
- [ ] Documentação atualizada

Comentários na revisão têm que ser específicos. Exemplo: em vez de "evite divisão sem tratamento de erro", sugerir `if (b == 0) throw new ArithmeticException(...)`.

## Critérios de aceitação

- [ ] Build e testes passando no pipeline
- [ ] Cobertura de testes maior que 80%
- [ ] Sem bugs críticos no SonarQube
- [ ] PR revisado e com todos os comentários resolvidos

## Autor

fk-ig
