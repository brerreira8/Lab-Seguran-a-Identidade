# Lab-Seguran-a-Identidade

# MICROSOFT ENTRA ID
 * É o esrviço de identidade central do Azure - gerencia usuários, grupos e aplicações, além de permitir SSO (login único) em vários serviços.

# AUTENTICAÇÃO
 * Suporta três métodos principais: senha + MFA (múltiplo fator), SSO e passwordless(ex: autenticação por biometria via windows hello).

# CONDITIONAL ACESS
 * Permite criaar regas do tipo "se o usuário estiver fora do país, exija MFA" - é um controle de acesso baseado em contexto.

# RBAC (Controle de acesso baseado em funções)
 * Defiine quem pode fazer ô qie em qual recurso, EX: um usuário pode ter permissão apenas para leitura em um grupo de recursos específicos.

# ZERO TRUST
 * Princípios de "nunca confie", sempre verifique" - nenhum acesso é concedido automaticamente mesmo dentro da rede corporativa.

# DEFENSE-IN-DEPTH (DEFESA DE PROFUNDIDADE)
 *Modelo de segurança em camadas: fśisica -> identidade -> perímetro -> rede -> computação -> aplicação -> dados. 
 * Se uma camada falhar, as outras protegem.

# MICROSOFT DEFENDER FOR CLOUD
 * Ferramenta que monitora a postura de segurança dos recursos Azure , identifica vulnerabilidade e dá recomendação de correção.
