# Adaptive engineering and evaluation review — rea

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: README/available contract and open PR metadata, not full source/runtime audit.

## Observed baseline
README referencia REA/morluto e ferramenta de engenharia reversa. Revisão de escopo, atribuição e governança, sem auditoria operacional.

## Method selection and rationale
Preservar referência e licença upstream; revisão de proveniência, limites de autorização e qualidade da documentação. Avaliação apenas de controles benignos e estáticos, sem melhorar capacidade de acesso a sistemas ou exploração.

## Candidate qualification scenarios
Registrar versão e origem de artefato permitido; fixture sintética local para testar metadados e documentação, negar escopo não autorizado. Distinguir proposta própria de comportamento comprovado upstream.

## Boundaries and next evidence
Nenhuma execução, exploração, engenharia reversa de software de terceiros ou alteração de funcionalidades. Não presumir licença/autorização; verificar divergências upstream antes de alterações legítimas.

## Adaptive lifecycle decision
For permitted material changes, inspect actual code, requirements, tests, decisions and risk; compare current approach, alternatives (including new ones), hybrid and simplification/no change. Research current primary sources when material and permitted; record date/version, evidence, fit, cost and limitations. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit capability versus essential contract; preserve approved criteria/frozen regressions, test benign and negative controls, distinguish actual evidence from mock, qualify the grader. Reassess when evidence changes; no new dependencies or universal gate. All scenarios NOT_RUN and subject to boundaries above.

## Research leads (recheck at adoption)
- https://csrc.nist.gov/Projects/ssdf
- https://www.nist.gov/cyberframework

## Preservation, provenance and defensive review (NOT_RUN)

Inventory source attribution, license and documented authorized purpose before any maintenance; distinguish local code from upstream references and unresolved provenance. Review only static documentation, dependency manifests and exposure of sensitive examples. If a fixture is needed, use harmless synthetic data with no real targets, secrets or exploit procedures. A successful build is not proof of safety or authorization. Prefer preserving historical scope or removing unnecessary sensitive details over modernizing functionality. Do not execute third-party offensive software, improve exploitation or add operational steps. [NIST SSDF](https://csrc.nist.gov/Projects/ssdf).

### Auditoria restrita de governança e proveniência (2026-12-15)

Baseline `c214fc44a8db4fe678fc23823f08d44b1b79ff52`, 9422 blobs inventariados. Leitura direcionada de [DISCLAIMER.md](https://github.com/Soturine/rea/blob/c214fc44a8db4fe678fc23823f08d44b1b79ff52/DISCLAIMER.md): distingue autorização para inspecionar de autorização para execução/intercepção/dispositivo, direitos de terceiros, privacidade e licenças, e declara que acesso público não equivale a permissão para toda operação. O inventário extenso não representa auditoria de código, testes ou capacidades. Preservar as fronteiras e atribuições existentes.

Proposta de metodologia somente para uso defensivo/autorizado: revisão de licenças, dependências e origem; documentação de escopo de análise e consentimento; distinguir resultado hipotético de evidência confirmada; fixtures inertes e sanitizadas para validação de relatórios e metadados, revisão independente de afirmações. Não operar bridge, dispositivos, binários ou serviços, ampliar funções de engenharia reversa, exploração, bypass de acesso/licença ou otimizar automação ofensiva. Não presumir que testes de upstream validam uma modificação local. Se uma revisão legítima futura for necessária, selecionar abordagem após análise de risco, licença e ambiente, documentando versão, escopo e limites. [NIST SSDF](https://csrc.nist.gov/Projects/ssdf) como referência de governança. Nenhum runtime, teste ou ferramenta de ataque executado. NOT_RUN.
