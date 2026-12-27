# NutriFácil · API

Projeto acadêmico em Java 17 e Spring Boot. A [interface web](https://github.com/LucasMKS/NutriFacil-Web) envia os dados dos formulários para esta API, que calcula IMC, taxa metabólica basal e uma estimativa de consumo de água. Também há uma consulta de alimentos por preferência e uma integração opcional para gerar receitas.

[Apresentação do trabalho](slides/NutriFacil-Apresentacao.pptx)

## Rodar e testar

Com o JDK 17 instalado, use o Maven Wrapper do projeto.

```sh
git clone https://github.com/LucasMKS/NutriFacil-A3.git
cd NutriFacil-A3
sh mvnw test
sh mvnw spring-boot:run
```

No PowerShell, use `.\mvnw.cmd test` e `.\mvnw.cmd spring-boot:run`. A API escuta em `http://localhost:8080` e os cálculos dispensam banco de dados.

## Experimentar a API

As rotas recebem `POST` com `Content-Type: application/json`. Nos exemplos abaixo, a mesma altura aparece em **metros para IMC** e em **centímetros para TMB**. A interface web faz essa conversão antes de enviar o formulário.

```sh
curl -X POST http://localhost:8080/api/tmb/calcular -H "Content-Type: application/json" -d '{"peso":70,"altura":175,"idade":25,"sexo":"M"}'
```

O [serviço de TMB](src/main/java/com/gqs/nutrifacil/service/TmbService.java) retorna o seguinte resultado para esses dados fictícios.

```json
{"tmb":1673.75}
```

| Rota | Exemplo de corpo | Campo de retorno |
| --- | --- | --- |
| `/api/imc/calcular` | `{"peso":70,"altura":1.75}` | `imc` e `classificacao` |
| `/api/agua/calcular` | `{"peso":70}` | `litrosPorDia` |
| `/api/dieta/recomendar` | `{"tipoDieta":"vegetariana","preferenciasLegumes":["Cenoura"]}` | `recomendacoes` |
| `/api/receitas-ia` | `{"tipoDieta":"vegetariana","preferenciasLegumes":["Cenoura"]}` | Lista de receitas com nome, ingredientes e modo de preparo |

O [serviço de dieta](src/main/java/com/gqs/nutrifacil/service/DietaService.java) filtra listas locais. Já a geração de receitas consulta a Perplexity e exige uma chave própria no servidor, configurada pela variável `PERPLEXITY_KEY`. Use dados fictícios ao testar.

Os [testes dos serviços](src/test/java/com/gqs/nutrifacil/service) cobrem os cálculos e a seleção de alimentos. O projeto tem finalidade didática.

## Autores

Lucas Marques, Gabriel, Wesley e William.

[Licença MIT](LICENSE)
