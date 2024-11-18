## Gerenciar Usuários
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_01 Gerenciar Usuários</td>
</tr>
<tr>
    <td>Função</td>
    <td>Permitir que o usuário master gerencie outros usuários no sistema.</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Usuário master, Sistema</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>O usuário master deve estar autenticado no sistema.</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>As alterações realizadas no gerenciamento de usuários são salvas e registradas.</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O usuário master acessa a funcionalidade de gerenciamento de usuários;<br>
        2. O sistema exibe a lista de usuários cadastrados;<br>
        3. O usuário master seleciona a ação desejada (criar, editar, remover ou definir nível de autorização);<br>
        4. O usuário master fornece as informações necessárias para a ação;<br>
        5. O sistema valida e registra a ação realizada;<br>
        6. O sistema salva os dados atualizados e registra a ação em logs auditáveis.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Informações inválidas</b><br>
        5. O sistema identifica informações inválidas fornecidas pelo usuário master;<br>
        6. O sistema notifica o erro e solicita correções.<br><br>
        <b>A2: Usuário inexistente</b><br>
        4. O sistema não encontra o usuário a ser editado ou removido;<br>
        5. O sistema notifica o usuário master do problema.<br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        <b>E1: Falha na conexão</b><br>
        5. O sistema não consegue salvar as alterações devido a falha de conexão;<br>
        6. O sistema exibe uma mensagem de erro e permite que o usuário tente novamente mais tarde.<br>
    </td>
</tr>
</table>

## Logar Usuário
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_02 Logar Usuário</td>
</tr>
<tr>
    <td>Função</td>
    <td>Permitir que os usuários façam login no sistema com autenticação individualizada.</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Usuário, Sistema</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>O sistema deve estar em operação e acessível ao usuário.</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>O usuário está autenticado e tem acesso às funcionalidades permitidas.</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O usuário acessa a tela de login;<br>
        2. O sistema solicita as credenciais (login e senha);<br>
        3. O usuário insere suas credenciais e envia;<br>
        4. O sistema valida as credenciais fornecidas;<br>
        5. O sistema autentica o usuário e registra o horário do login.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Credenciais inválidas</b><br>
        4. O sistema identifica que as credenciais fornecidas estão incorretas;<br>
        5. O sistema exibe uma mensagem de erro solicitando correção das informações.<br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        <b>E1: Falha na autenticação</b><br>
        4. O sistema não consegue validar as credenciais devido a problemas técnicos;<br>
        5. O sistema exibe uma mensagem de erro ao usuário e registra o problema.<br>
    </td>
</tr>
</table>

## Operar Elevadores
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_03 Operar Elevadores</td>
</tr>
<tr>
    <td>Função</td>
    <td>Permitir que os usuários ou passageiros chamem e utilizem os elevadores.</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Usuário, Passageiro, Sistema</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>Os elevadores devem estar em operação normal.</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>O elevador realiza o transporte do passageiro até o destino solicitado.</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O usuário/passageiro chama o elevador através da botoeira externa;<br>
        2. O sistema registra a chamada e envia o elevador disponível;<br>
        3. O usuário/passageiro entra no elevador e seleciona o andar desejado;<br>
        4. O sistema registra o andar selecionado e direciona o elevador para o destino;<br>
        5. O elevador chega ao andar solicitado, e o sistema registra a operação como concluída.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Carga máxima excedida</b><br>
        5. O sistema identifica que a carga máxima foi excedida;<br>
        6. O sistema emite um aviso e impede a movimentação do elevador até que a carga seja reduzida.<br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        <b>E1: Falha no sistema</b><br>
        4. O sistema não consegue processar a chamada do elevador;<br>
        5. O sistema exibe uma mensagem de erro e sugere usar outro elevador.<br>
    </td>
</tr>
</table>

## Monitorar Status Elevadores
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_04 Monitorar Status Elevadores</td>
</tr>
<tr>
    <td>Função</td>
    <td>Exibir o status operacional dos elevadores em tempo real.</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Administrador, Sistema</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>O sistema e os elevadores devem estar operando normalmente.</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>O status dos elevadores é monitorado em tempo real.</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O administrador acessa a funcionalidade de monitoramento;<br>
        2. O sistema exibe informações como andar atual, direção (subindo/descendo) e andares agendados;<br>
        3. O sistema atualiza o status em tempo real.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Erro de sincronização</b><br>
        3. O sistema falha em atualizar o status de um elevador;<br>
        4. O sistema exibe uma notificação de erro ao administrador.<br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        <b>E1: Falha técnica</b><br>
        3. O sistema perde conexão com os elevadores;<br>
        4. O sistema exibe uma mensagem de erro ao administrador e tenta reconectar.<br>
    </td>
</tr>
</table>

## Realizar Operações de Emergência
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_05 Realizar Operações de Emergência</td>
</tr>
<tr>
    <td>Função</td>
    <td>Gerenciar operações em situações de emergência, como incêndios ou evacuações.</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Administrador, Sistema</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>Uma situação de emergência deve estar detectada ou sinalizada no sistema.</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>Os elevadores respondem conforme os protocolos de emergência.</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O sistema detecta uma situação de emergência ou recebe um sinal manual;<br>
        2. O sistema executa os protocolos de emergência apropriados:<br>
           - Para incêndio: leva os elevadores ao térreo e abre as portas automaticamente;<br>
           - Para outras emergências: para no andar mais próximo e abre as portas.<br>
        3. O sistema desativa os elevadores até a normalização da situação.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Falha no protocolo</b><br>
        3. O sistema não consegue executar completamente o protocolo de emergência;<br>
        4. O sistema notifica o administrador para intervenção manual.<br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        <b>E1: Falha técnica</b><br>
        3. O sistema não consegue responder a emergências devido a falha de hardware ou software;<br>
        4. O sistema exibe mensagem de erro e orienta evacuação manual.<br>
    </td>
</tr>
</table>

## Customizar Gestão dos Elevadores
<table border="1">
<tr>
    <td><b>Caso de Uso</b></td>
    <td><b>Descrição</b></td>
</tr>
<tr>
    <td>Identificador</td>
    <td>UC_06 Customizar Gestão dos Elevadores</td>
</tr>
<tr>
    <td>Função</td>
    <td>Permitir configurar os elevadores conforme necessidades específicas da unidade hoteleira.</td>
</tr>
<tr>
    <td>Atores</td>
    <td>Administrador, Sistema</td>
</tr>
<tr>
    <td>Pré-Condição</td>
    <td>O administrador deve estar autenticado no sistema.</td>
</tr>
<tr>
    <td>Pós-Condição</td>
    <td>As configurações personalizadas são salvas e aplicadas ao sistema.</td>
</tr>
<tr>
    <td>Fluxo Principal</td>
    <td>
        1. O administrador acessa a funcionalidade de customização;<br>
        2. O sistema exibe as opções disponíveis (configuração de quantidade de elevadores, divisão de serviços, andares VIP, etc.);<br>
        3. O administrador seleciona e configura as opções desejadas;<br>
        4. O sistema valida as configurações e salva as alterações;<br>
        5. O sistema aplica as configurações aos elevadores.
    </td>
</tr>
<tr>
    <td>Fluxo Alternativo</td>
    <td>
        <b>A1: Configuração inválida</b><br>
        4. O sistema detecta configurações inconsistentes ou inválidas;<br>
        5. O sistema notifica o administrador e solicita correções.<br>
    </td>
</tr>
<tr>
    <td>Fluxo de Exceção</td>
    <td>
        <b>E1: Falha ao aplicar configurações</b><br>
        5. O sistema não consegue aplicar as configurações devido a erro técnico;<br>
        6. O sistema exibe uma mensagem de erro e registra o problema.<br>
    </td>
</tr>
</table>
