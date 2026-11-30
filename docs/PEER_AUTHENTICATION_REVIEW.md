# Revisão de autenticação entre pares

**Estado:** proposta para revisão independente; gate de implementação aberto.  
**Missão Central:** `7bf40526-0088-49e6-9652-2af084b5b50c` — MafraDesk, identidade e consentimento entre pares.  
**Repositório:** [lucasmafra-creator/mafradesk](https://github.com/lucasmafra-creator/mafradesk), branch `main`.  
**Base revisada:** `efc103d88031eb1252db541b6996423a6b0b6275` (17/10/2026).  
**Revisão registrada em:** 30/11/2026.

## Resultado do diagnóstico

O fluxo de conexão remota e a autenticação entre pares ainda não estão implementados. O protótipo atual cria um identificador e um código temporário de 128 bits com validade de dez minutos, mas o código ainda não é consumido por uma sessão. A documentação existente corretamente mantém conexões externas bloqueadas até a definição e revisão da autenticação.

Não foi escolhida uma biblioteca para implementação. A alternativa mais alinhada ao modelo de dois pares que compartilham um convite é **CPace**, mas o candidato público encontrado não está pronto para adoção: o crate `pake-cpace` está na versão `0.1.0`, documenta conformidade com a revisão 6 (2022) do Internet-Draft e tem apenas um commit público de lançamento observado em 04/06/2026. O draft atual consultado é a revisão 21, em estado ativo e em edição pelo RFC Editor; portanto, não há equivalência de versão demonstrada entre a biblioteca e o texto atual. CPace permanece somente uma opção para avaliação, sujeita a revalidação de manutenção, compatibilidade, escopo da auditoria e integração multiplataforma.

OPAQUE (RFC 9807) tem especificação publicada, porém seu modelo é augmented PAKE cliente/servidor com etapa de registro e arquivo de credenciais do cliente. Isso não corresponde diretamente ao convite efêmero simétrico entre dois pares do MafraDesk. Não foi selecionado como substituto automático.

**Conclusão do gate:** nenhuma autenticação está aprovada para implementação. Não abrir conexão externa, transportar mídia ou habilitar controle remoto até que a proposta seja atualizada e aprovada por revisão criptográfica independente.

## Modelo de ameaça e invariantes

Ativos: código temporário do convite, chaves efêmeras da sessão, impressões digitais dos certificados DTLS, estado de consentimento e fluxo de tela/entrada. Adversários considerados: relay WebSocket comprometido ou malicioso, rede controlada, peer errado, replay, tentativa automatizada de códigos e desconexão/race durante o handshake.

Invariantes obrigatórios para qualquer desenho aprovado:

1. O identificador serve apenas para encaminhamento; nunca autentica um peer.
2. O convite é aleatório, curto, de uso único e expira. Consumo e criação da sessão devem ser atômicos; convite expirado, usado, revogado ou com formato inválido falha fechado.
3. A prova de PAKE e a confirmação da chave devem vincular o contexto completo da sessão: versão do protocolo, papéis host/controlador, identificadores das duas partes, nonce/ID da sessão, parâmetros negociados e as impressões DTLS de ambos os lados. O transcript inteiro deve ser autenticado para impedir substituição ou divisão de sessão pelo relay.
4. Código, prova, SDP, impressões completas, entrada remota e conteúdo de tela não aparecem em logs, telemetria ou mensagens de erro.
5. Limites de tentativas e atrasos são aplicados no relay e no cliente, com limites por convite, origem e sessão. Excesso invalida/revoga o convite; o cliente não pode contornar o limite repetindo a conexão.
6. Nenhuma captura, envio de mídia ou entrada remota começa antes de identidade autenticada e consentimento explícito visível do host. Recusa, revogação ou desconexão em qualquer estado interrompe o fluxo dos dois lados e invalida a sessão.
7. A sinalização usa mensagens versionadas, esquemas estritos, tamanho limitado e estados permitidos. Mensagens desconhecidas, fora de ordem ou inválidas encerram a tentativa sem fallback permissivo.
8. Credenciais TURN são temporárias e emitidas pelo servidor; segredo estático nunca é embutido no aplicativo.

## Contratos de sinalização a especificar

A versão do protocolo deve definir esquemas estritos e limites para: criação de convite; ingresso no convite; troca de mensagens opacas do PAKE; confirmação do transcript/chave; negociação WebRTC; consentimento explícito; revogação e encerramento. Cada mensagem deve conter versão, ID aleatório de sessão, papel e nonce/contexto necessários. O relay só encaminha mensagens permitidas e não decide autenticação nem consentimento. O cliente valida estado e vínculo criptográfico antes de aceitar qualquer mensagem.

Detalhes de codificação, campos e compatibilidade permanecem pendentes de revisão independente. Não se deve codificar um contrato parcial como se fosse o protocolo aprovado.

## Plano negativo de aceitação

Executar em harness isolado com dados fictícios antes de habilitar qualquer serviço externo. Todos os casos devem resultar em falha fechada e deixar captura/entrada desativadas.

| Caso | Resultado obrigatório |
|---|---|
| Código ou peer errado | Sem chave confirmada, sessão rejeitada |
| Mensagem de PAKE ou confirmação repetida/reordenada | Replay/out-of-order rejeitado |
| Convite expirado, consumido ou revogado | Entrada recusada; convite não reutilizável |
| Relay altera, substitui ou divide transcript/SDP/fingerprint | Confirmação falha; sessão encerrada |
| Fingerprint DTLS do peer difere do valor vinculado ao PAKE | Sem mídia/controle |
| Desconexão em cada estado do handshake | Ambos os lados limpam estado e credenciais efêmeras |
| Host recusa ou revoga consentimento durante a sessão | Captura/entrada param imediatamente |
| Tentativas acima do limite ou corrida de consumo do convite | Rate limit/invalidação; no máximo uma sessão consome o convite |
| Mensagem desconhecida, oversized ou com versão incompatível | Rejeição sem downgrade |

Este é um plano, não evidência de execução. Nenhum teste de protocolo ou QA de dois dispositivos foi executado nesta revisão.

## Critérios restantes para liberar implementação

- Revisor independente de criptografia confirma construção, binding do transcript e modelo de papéis.
- Decisão escrita sobre CPace: compatibilidade com o draft que chegar à publicação, manutenção atual, revisão do relatório Cure53 em relação ao commit/versionamento avaliado, licença/avisos e viabilidade Rust/native ou WASM para Windows e plataformas futuras.
- Contratos versionados e testes negativos aprovados antes de qualquer conexão externa.
- Depois da implementação, lockfile e inventário de licenças revisados, testes automatizados e QA em dois dispositivos/redes, com evidência vinculada a commit e ambiente.

## Evidências consultadas

- [Arquitetura do projeto](ARCHITECTURE.md), [segurança](../SECURITY.md), [roadmap](ROADMAP.md) e [inventário de licenças](LICENSES.md), na base registrada acima.
- [CPace-Ristretto255 da 1Password](https://github.com/1Password/cpace): README e `Cargo.toml`; informa versão `0.1.0`, Rust/`no_std`, suporte a confirmação de chave, rastreamento da revisão 6 (2022) e licença MIT OR Apache-2.0.
- [Auditoria Cure53 publicada pelo projeto](https://github.com/1Password/cpace/blob/main/assets/2022-Cure53-Audit.pdf): o README afirma “sem findings significativos”; escopo e commit auditado precisam ser confirmados contra qualquer versão que venha a ser usada.
- [CPace Internet-Draft atual consultado](https://datatracker.ietf.org/doc/draft-irtf-cfrg-cpace/): revisão 21; em 30/11/2026 o Datatracker mostrava envio ao RFC Editor e edição inicial em andamento. O draft não era RFC publicado nessa consulta.
- [RFC 8125](https://www.rfc-editor.org/rfc/rfc8125.html), [RFC 9382 (SPAKE2)](https://www.rfc-editor.org/rfc/rfc9382.html) e [RFC 9807 (OPAQUE)](https://www.rfc-editor.org/rfc/rfc9807.html): contexto para distinguir PAKE balanceado e augmented cliente/servidor.

**Verificação nesta etapa:** revisão documental e de fontes primárias concluída; nenhum código/runtime alterado; testes não executados; revisão independente, integração e QA pendentes.
