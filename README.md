# DietLife

Diário alimentar desenvolvido em equipe na UTFPR para a disciplina de Gerência de Configuração e Manutenção de Software. O usuário registra os alimentos de cada refeição e acompanha o total de calorias por turno e por dia. O projeto também demonstra como testes automatizados controlam a publicação na Vercel.

[Aplicação publicada](https://dietlife-xi.vercel.app/) · [GitHub Actions](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/actions) · [Evidências de entrega](#evidências-e-rastreabilidade)

> A nova interface está na branch `interface/inicio-3d`. A Vercel recebe as entregas da `main`. Para conferir qual commit está em produção, abra o [version.json](https://dietlife-xi.vercel.app/version.json).

## Como usar

1. Na tela inicial, selecione **Como funciona** e escolha uma refeição. O exemplo mostra os alimentos e a soma das calorias com dados fictícios.
2. Selecione **Abrir meu diário**. Com o Supabase configurado, entre na sua conta ou crie uma.
3. Escolha a data e selecione **Adicionar alimento** no cartão da refeição. Informe o nome e as calorias e salve.
4. Confira o subtotal da refeição e o resumo do dia. Ao editar ou excluir um alimento, o diário recalcula os totais.

O diário organiza os registros em café da manhã, almoço, café da tarde e jantar. O usuário informa as calorias. O aplicativo não calcula necessidades nutricionais nem prescreve dietas.

## Execução local

Use Git, Node.js 22.x, npm e um navegador atualizado. Para experimentar a versão com a nova interface, execute em um terminal:

```bash
git clone --branch interface/inicio-3d https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software.git
cd Gerencia-de-conf-e-manutencao-de-software
npm ci
npm run dev
```

Abra a [tela inicial](http://localhost:3000/) ou acesse diretamente o [diário](http://localhost:3000/diario.html). Mantenha o servidor em execução para que a API de validação funcione. Para encerrar, pressione `Ctrl+C`.

### Autenticação e armazenamento

O cliente já inclui a configuração pública do Supabase. A aplicação usa Supabase Auth e armazena as refeições no PostgreSQL. O [schema SQL](supabase/schema.sql) define as políticas de acesso por usuário com Row Level Security.

Para usar outra instância, siga as [instruções de configuração](supabase/README.md) e confira os valores lidos pelo [cliente Supabase](src/js/supabase-client.js). Use apenas a URL e a chave pública no navegador.

Para testar o diário localmente sem uma conta, insira o bloco abaixo em `src/diario.html`, antes do carregamento de `/js/app.js`, apenas na sua cópia local.

```html
<script>
  window.__DIETLIFE_CONFIG__ = { supabaseUrl: "", supabaseAnonKey: "" };
</script>
```

Nesse modo, os registros ficam no navegador e não são sincronizados entre dispositivos. Remova o bloco e recarregue a página para voltar à configuração padrão.

## Interface e animações

A página inicial usa **WebGL** para desenhar três limões a partir da malha `Prop_Lemon_2_modShape`, extraída de `Prop_Lemon.mb`. O material combina contorno escuro, cores chapadas e sombras em faixas. A geometria está incorporada ao projeto, dispensando a instalação do Maya.

O **GSAP 3.13.0** controla a entrada dos elementos, a rotação de 16 segundos por volta e a resposta ao movimento do cursor. Quando o navegador não oferece WebGL, a página usa imagens estáticas. A preferência de movimento reduzido do sistema desativa a rotação automática e a interação 3D com o cursor.

Os cartões destacam o subtotal de calorias e exibem uma faixa colorida ao receber foco ou ao passar o cursor. As transições entre páginas usam a API View Transitions nos navegadores compatíveis.

## Estrutura do projeto

| Caminho | Função |
| --- | --- |
| [src/index.html](src/index.html) | Página inicial, cena 3D e demonstração interativa |
| [src/diario.html](src/diario.html) | Diário alimentar e formulários de registro e conta |
| [src/css/](src/css/) | Estilos do diário e efeitos compartilhados em [motion.css](src/css/motion.css) |
| [src/js/lemon-cartoon.js](src/js/lemon-cartoon.js) | Malha, renderização WebGL e imagens alternativas |
| [src/vendor/](src/vendor/) | Cópia local do GSAP |
| [src/js/](src/js/) | Lógica do diário, validação, autenticação e armazenamento |
| [api/validate-meal.js](api/validate-meal.js) | Validação HTTP antes de salvar o alimento |
| [scripts/](scripts/) | Servidor local e build |
| [tests/](tests/) | Testes unitários e de integração com o Node Test Runner |
| [supabase/](supabase/) | Configuração do banco e políticas de acesso |
| [vercel.json](vercel.json) | Configuração de hospedagem |

## Equipe

| Integrante | Responsabilidade principal |
|---|---|
| Matheus Costa | Liderança de integração, Git, testes unitários, CI/CD e publicação |
| Alexandre de Lucas | Autenticação, persistência e configuração do Supabase |
| Camille Dal´ Lin | Edição e exclusão de alimentos, interface e feedback |
| Matheus de Jesus | Testes de integração HTTP da API |
| Nelson Meirelles da Costa Junior | Documentação e organização das evidências |

## Build e testes

```bash
npm run build
npm test
```

O build prepara `dist/` e gera `dist/version.json` com a identificação do commit. A suíte contém oito testes:

| Tipo | Cenário | Resultado esperado |
|---|---|---|
| Unitário | Alimento válido | Aceito |
| Unitário | Calorias negativas | Rejeitado |
| Unitário | Nome vazio | Rejeitado |
| Unitário | Soma de 90 e 130 kcal | 220 kcal |
| Unitário | Turno inválido | Rejeitado |
| Integração | POST com alimento válido | HTTP 200 |
| Integração | POST com calorias negativas | HTTP 422 |
| Integração | POST sem nome | HTTP 422 |

Os testes de integração iniciam um servidor local e exercitam `POST /api/validate-meal`, verificando status e corpo da resposta. Não dependem de acesso ao Supabase.

### Verificação manual da interface

- Alterne as refeições de exemplo e confira se os itens e o subtotal acompanham a seleção.
- Navegue até o diário pelo teclado, cadastre um alimento, edite as calorias e exclua o registro. Confira os totais a cada etapa.
- Teste a página em uma tela estreita e com movimento reduzido ativado. Verifique se os controles continuam acessíveis e se os limões permanecem estáticos.

## Versionamento e CI/CD

O fluxo adota branches de trabalho e Pull Requests para integração na `main`. Exemplos: [PR #5 – frontend](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/pull/5), [PR #6 – autenticação](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/pull/6) e [PR #7 – testes HTTP](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/pull/7).

O workflow [ci-cd.yml](.github/workflows/ci-cd.yml) é disparado por push, Pull Request para `main` ou execução manual:

1. **CI:** checkout, Node.js 22, `npm ci`, `npm run build`, `npm test` e upload do artefato `dietlife-build`.
2. **CD:** depende de `ci` (`needs: ci`) e só publica quando a referência é `main` e o evento não é Pull Request. A Vercel CLI recupera a configuração, constrói a versão de produção e publica com `--prebuilt --prod`.
3. A publicação Git direta da Vercel foi desativada. O job de CD utiliza `VERCEL_TOKEN`, `VERCEL_ORG_ID` e `VERCEL_PROJECT_ID` armazenados nos secrets do GitHub.

O artefato do CI é uma saída de distribuição auditável; o job CD prepara separadamente o build da Vercel a partir do mesmo commit. A solução automatiza tanto a preparação da entrega quanto a implantação em produção após validação.

## Evidências e rastreabilidade

| Execução | Commit | Resultado |
|---|---|---|
| #12 | `ef9ae19` | CI e publicação aprovados |
| [#13](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/actions/runs/45686777797) | `26abd6b` | Teste reprovado; publicação não executada |
| [#14](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/actions/runs/45687103648) | `12fc3ff` | Recuperação e publicação aprovadas |
| [#31](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/actions/runs/45713082003) | `3458188` | Versão integrada aprovada (referência consultada em 25/11/2026) |
| [#55](https://github.com/MatheusOliveiraCosta/Gerencia-de-conf-e-manutencao-de-software/actions/runs/48185592438) | `5faf39b` | Build e testes aprovados na branch da interface 3D |

Na execução #13, a equipe alterou o resultado esperado do teste de soma de 220 para 300 kcal para demonstrar o bloqueio da publicação. Na execução #14, a correção do valor esperado liberou a entrega.

## Limitações dos testes

Os oito testes automatizados cobrem o domínio e a API de validação. A renderização 3D, a autenticação remota, a persistência e o isolamento entre contas exigem verificação manual. Para testar a persistência remota, use duas contas de demonstração e confirme que cada uma vê apenas seus próprios registros.

## Documentação e uso de IA

O relatório e as evidências ficam em `docs/`. ChatGPT foi utilizado no planejamento, geração de código inicial e testes, orientação do pipeline, resolução de problemas e apoio à documentação. A equipe executou comandos, integrou contribuições e verificou os resultados. As demais ferramentas usadas por cada integrante e a revisão efetivamente realizada devem ser registradas no documento técnico.

O Codex também auxiliou na implementação da tela inicial, na conversão da malha 3D e na atualização deste README.

## Licença

O código do projeto usa a [licença MIT](LICENSE). O [GSAP](src/vendor/gsap-3.13.0.min.js) segue os [termos da GreenSock](https://gsap.com/standard-license).
