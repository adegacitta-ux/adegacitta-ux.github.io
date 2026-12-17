# Arquitetura do Portal Città

## Objetivo
Unificar a experiência digital do Città Boteco de Vinhos sob um único domínio próprio, preservando as aplicações e os bancos de dados existentes.

## Endereços propostos
- `cittaboteco.com.br/`: site público e entrada do ecossistema.
- `cittaboteco.com.br/rh-citta/`: RH Città.
- `cittaboteco.com.br/karaoke/`: Fila do Boteco.
- `cittaboteco.com.br/minha-citta/`: área do cliente.

O domínio sugerido ainda precisa ter disponibilidade confirmada e ser registrado. Os caminhos são a arquitetura inicial preferida, não endereços já publicados.

## Por que começar com caminhos no mesmo domínio
O RH atual tem um fluxo específico de autenticação Google para iPhone/PWA: o retorno do login usa uma página hospedada no domínio raiz `adegacitta-ux.github.io`. O repositório `adegacitta-ux.github.io` contém hoje essa página de retorno e a rota `/rh-citta/`. Manter portal e aplicações no mesmo domínio ajuda a preservar o fluxo de retorno e reduz a complexidade de cookies e autenticação entre subdomínios.
A migração para o domínio próprio exigirá atualizar e testar a configuração de domínio autorizado e o retorno OAuth do Firebase, especialmente no iOS instalado como PWA.

## Aplicações e responsabilidades
- **Portal público:** apresentação, cardápio, agenda, informações e início de reserva.
- **Minha Città:** conta do cliente com autenticação Google, dados cadastrais, reservas próprias e benefícios do Vizinhos do Boteco.
- **RH Città:** sistema existente de gestão de equipe, escalas, metas, ponto e reservas.
- **Fila do Boteco:** sistema existente de karaokê e operação do DJ.

## Princípios técnicos
1. Manter RH e karaokê como aplicações independentes; não reescrever sistemas estáveis apenas para unificar o endereço.
2. Compartilhar identidade visual, navegação e, quando viável, autenticação; não compartilhar permissões implicitamente.
3. Usar Firebase Authentication com Google para Minha Città. O login Google identifica a pessoa, mas não concede perfil administrativo nem acesso ao RH.
4. Criar perfis de cliente em coleção própria do Firestore, vinculados ao UID autenticado.
5. Cada cliente só pode ler e alterar os próprios dados permitidos. Dados administrativos, financeiros e dados de outros clientes ficam bloqueados por regras.
6. Reservas devem ter ID estável e fluxo idempotente. O site não deve gravar diretamente em coleções internas do RH; a integração deve passar por API/Cloud Functions com validação de dados e autorização.
7. Manter Realtime Database do karaokê isolado. Integrações futuras devem usar endpoints explícitos, sem expor credenciais ou regras administrativas.
8. Configurar o domínio próprio em Firebase Authentication, OAuth Google, HTTPS e DNS. Não remover o domínio atual até validar todos os fluxos.
9. Fazer migração gradual, com testes e possibilidade de rollback. Não alterar produção do RH ou do karaokê durante a implantação inicial do portal.

## Fases
### Fase 1 — Fundação
- Portal público inicial no domínio raiz.
- Documentação de arquitetura.
- Preservar a rota atual de retorno de autenticação do RH.
- Preparar roteamento dos módulos sob o mesmo domínio.

### Fase 2 — Minha Città
- Login Google.
- Perfil do cliente.
- Área de reservas próprias.
- Preferências e benefícios do clube, conforme regras aprovadas.

### Fase 3 — Integrações
- API segura para criar/consultar/alterar/cancelar reservas.
- Sincronização com o RH e Google Calendar sem eventos duplicados.
- Agenda de eventos compartilhada.
- Acesso ao karaokê conforme perfil.

### Fase 4 — Domínio e publicação
- Compra e configuração do domínio.
- DNS, HTTPS e domínios autorizados no Firebase/Google OAuth.
- Testes mobile, segurança, SEO e publicação gradual.

## Decisões ainda necessárias
- Confirmar disponibilidade e registrar o domínio em nome da empresa/responsável escolhido.
- Definir provedor de hospedagem e DNS.
- Confirmar quais benefícios do Vizinhos do Boteco serão exibidos e como serão validados.
- Aprovar política de privacidade, termos e regras de cancelamento de reservas.
- Definir quais ações de reserva o cliente poderá executar sozinho.

## Situação
Documento de arquitetura inicial. Nenhuma compra de domínio, alteração de DNS, mudança de regras Firebase ou publicação em produção foi realizada nesta fase.
