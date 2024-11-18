# Requisitos Funcionais

### Gestão e Controle de Elevadores
<table>
<tr>
<td><b>RF01</b></td> <td>O sistema deve permitir que todos os elevadores só sejam controlados a partir de uma Sala de Comando centralizada.</td>
</tr>
<tr>
<td><b>RF02</b></td> <td>O sistema deve permitir configurar a quantidade de elevadores para cada unidade da rede de hotéis.</td>
</tr>
<tr>
<td><b>RF03</b></td> <td>O sistema deve permitir configurar a divisão de serviços para unidades com mais de 20 andares.</td>
</tr>
<tr>
<td><b>RF04</b></td> <td>O sistema deve permitir configurar andares VIP com acesso exclusivo por reconhecimento facial.</td>
</tr>
<tr>
<td><b>RF05</b></td> <td>O sistema deve registrar todas as ações realizadas em logs auditáveis.</td>
</tr>
<tr>
<td><b>RF06</b></td> <td>O sistema deve exibir a data e hora do último login dos usuários autorizados.</td>
</tr>
</table>

### Operação dos Elevadores
<table>
<tr>
<td><b>RF07</b></td> <td>O sistema deve permitir que os usuários chamem os elevadores através de botoeiras externas.</td>
</tr>
<tr>
<td><b>RF08</b></td> <td>O display interno do elevador deve indicar o andar atual e os próximos andares onde o elevador vai parar.</td>
</tr>
<tr>
<td><b>RF09</b></td> <td>O lado externo de cada elevador deve possuir um indicador de sentido (subindo ou descendo) e do andar atual.</td>
</tr>
<tr>
<td><b>RF10</b></td> <td>O sistema deve detectar situações em que a carga máxima de um elevador foi excedida, emitindo um aviso e parando o elevador até a regularização.</td>
</tr>
<tr>
<td><b>RF11</b></td> <td>Em caso de incêndio, todos os elevadores devem se dirigir ao térreo e abrir as portas automaticamente.</td>
</tr>
<tr>
<td><b>RF12</b></td> <td>Em outras emergências, os elevadores devem se dirigir ao andar mais próximo, abrir as portas para evacuação e permanecer inoperantes após a evacuação.</td>
</tr>
</table>

### Gestão de Usuários
<table>
<tr>
<td><b>RF13</b></td> <td>O sistema deve permitir o login individualizado de usuários com autenticação por login e senha.</td>
</tr>
<tr>
<td><b>RF14</b></td> <td>O usuário master deve gerenciar outros usuários, incluindo criação, edição, remoção e definição de níveis de autorização.</td>
</tr>
</table>

---

# Requisitos Não Funcionais

<table>
<tr>
<td><b>RNF01</b></td> <td>O sistema deve garantir a autenticação segura dos usuários através de métodos robustos de proteção de dados.</td>
</tr>
<tr>
<td><b>RNF02</b></td> <td>O sistema deve ser escalável para atender a redes de hotéis com diferentes tamanhos e configurações de elevadores.</td>
</tr>
<tr>
<td><b>RNF03</b></td> <td>O sistema deve oferecer alta disponibilidade, operando 24/7 sem interrupções.</td>
</tr>
<tr>
<td><b>RNF04</b></td> <td>O sistema deve ser compatível com sistemas de câmeras existentes para integração com reconhecimento facial.</td>
</tr>
<tr>
<td><b>RNF05</b></td> <td>Os logs de ações do sistema devem ser exportáveis em formatos padrão, como CSV e PDF, para auditorias externas.</td>
</tr>
<tr>
<td><b>RNF06</b></td> <td>O sistema deve responder em tempo real para chamadas de elevadores e ações de emergência.</td>
</tr>
</table>
