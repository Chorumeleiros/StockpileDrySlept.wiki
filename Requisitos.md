### Requisitos de usuário

1. Para a inclusão de novos produtos é necessário, primeiramente, checar se já existe em sistema através de seu código ou nome. Caso não exista, deve ser fornecido nome, código, descrição e quantidade. Caso exista, apenas a quantidade será inserida. A data será inserida automaticamente, baseada na data de inclusão.
2. Durante a inclusão de produtos no estoque será necessário selecionar o fornecedor em uma lista.
3. Se houver a necessidade de incluir novos fornecedores, poderá ser feito através do perfil do administrador do sistema fornecendo CNPJ e nome da empresa.
4. O estoque mostrará apenas a lista de produtos, as opções para incluí-los e pesquisá-los.
5. Para a saída de produtos é necessário fornecer seus códigos ou nomes e quantidades e selecionar o cliente em uma lista. A data de pedido será inserida automaticamente, baseada na data de inclusão. 
6. Se houver a necessidade  de incluir o cliente, poderá ser feito através do perfil do administrador do sistema fornecendo CPF e nome do cliente.
7. Os itens só serão deduzidos do estoque após o pedido ser finalizado.
8. Após ser gerado, o pedido poderá ser consultado por seu número ou através de uma lista, disponível na página de pedidos.
9. O acesso ao sistema é feito através do ID e senha do funcionário, cadastrados pelo administrador do sistema, ao informar ao sistema seu nome e CPF. O ID é gerado automaticamente.

### Requisitos descritivos

Antes de qualquer ação dentro do sistema de estoque, o funcionário deve acessá-lo com seu ID e senha, previamente cadastrados pelo administrador do sistema ao fornecer o CPF e nome do funcionário, gerando automaticamente seu ID. Após o acesso, a tela de estoque exibirá uma lista com os itens e suas respectivas quantidades e as opções para inclusão e pesquisa de itens no estoque. Para a inclusão do item, é necessário fornecer ao sistema seu código, nome, descrição e quantidade enquanto a data, será inserida automaticamente e o fornecedor, selecionado em uma lista. Para consultar um item, bastará fornecer seu código ou nome. Na tela de pedido, uma lista com os últimos pedidos mostrará o número e data dos pedidos. Para registrar um novo pedido é necessário selecionar o cliente em uma lista e inserir os produtos, buscando-os por nome ou código, e quantidade. O número e data do pedido serão fornecidos automaticamente. Os pedidos podem ser consultados pelo número do pedido. Os itens só serão deduzidos do estoque após a finalização do pedido. Os clientes e fornecedores serão cadastrados apenas pelo administrador do sistema fornecendo seus respectivos nomes e números únicos de registro (CPF ou CNPJ).

### Requisitos de sistema

<table>
  <thead>
    <tr>
      <th><b>RF1</b></th>
      <th><b>Incluir produto</b></th>
    </tr>
  <thead>
  <tbody>
    <tr>
      <td colspan="2">Na tela inicial aparecerá uma lista com os produtos em estoque. Haverá uma opção para incluir novos produtos fornecendo ao sistema seu código, nome, descrição e quantidade. Caso o código já exista em estoque, apenas a quantidade será adicionada. O fornecedor deve ser selecionado em uma lista, previamente cadastrados pelo administrador. A data será inserida automaticamente, baseada na data de inclusão. Uma mensagem de que a inclusão foi concluída com sucesso deve ser exibida, caso não haja problemas. Caso contrário, uma mensagem de erro deve ser exibida.</td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Usuário do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF1.1</b></td>
      <td>Para a inclusão de produtos no estoque, o código, nome, descrição e quantidade devem ser fornecidos pelo funcionário. O fornecedor será selecionado em uma lista, já cadastrados pelo administrador do sistema. A data será inserida automaticamente, baseada na data de inclusão.</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF1.2</b></td>
      <td>Se o código já existir, apenas a quantidade deve ser adicionada ao item.</td>
    </tr>
    <tr>
      <td><b>RNF1.3</b></td>
      <td>Após confirmar a inclusão, uma mensagem de que a inclusão foi feita com sucesso deve ser exibida. Se houver alguma falha, uma mensagem de erro deve ser exibida.</td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td>RF3, RF4</td>
    </tr>
      </tbody>
</table>

<table>
  <thead>
    <tr>
      <th><b>RF2</b></th>
      <th><b>Fazer pedido</b></th>
    </tr>
  <thead>
  <tbody>
    <tr>
      <td colspan="2">Para fazer um pedido, a data e o número de pedido serão atribuídos automaticamente pelo sistema e, para a inclusão dos itens, o funcionário fornecerá o código ou nome e quantidade. Se a quantidade escolhida no pedido for maior do que houver disponível no estoque ou o código ou o nome forem inválidos, uma mensagem de erro deve ser exibida. Os itens só serão efetivamente deduzidos do estoque após a finalização do pedido.</td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Usuário do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF2.1</b></td>
      <td>Para um pedido ser feito, o funcionário deve fornecer o código e quantidade do produto. A data e o número do pedido serão atribuídos automaticamente pelo sistema.</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF2.2</b></td>
      <td>Caso a quantidade informada seja maior do que a quantidade em estoque ou o código do produto não exista, uma mensagem de erro deve ser exibida.</td>
    </tr>
    <tr>
      <td><b>RNF2.3</b></td>
      <td>Os itens só serão deduzidos do estoque após a finalização do pedido.</td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td>RF1, RF3, RF5</td>
    </tr>
      </tbody>
</table>

<table>
  <thead>
    <tr>
      <th><b>RF3</b></th>
      <th><b>Incluir funcionário</b></th>
    </tr>
  <thead>
  <tbody>
    <tr>
      <td colspan="2">A inclusão do funcionário será feita pelo administrador fornecendo ao sistema nome e CPF. O ID será gerado automaticamente. O ID é único para cada funcionário.</td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Administrador do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF3.1</b></td>
      <td>Para incluir um funcionário, o administrador deve fornecer ao sistema o CPF e nome do funcionário. O ID será gerado automaticamente.</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF3.2</b></td>
      <td>O ID de funcionário é único para cada funcionário.</td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td>-</td>
    </tr>
  </tbody>


<table>
  <thead>
    <tr>
      <th><b>RF4</b></th>
      <th><b>Incluir fornecedor</b></th>
    </tr>
  <thead>
  <tbody>
    <tr>
      <td colspan="2">O fornecedor será incluído pelo administrador fornecendo ao sistema seu CNPJ e nome da empresa, sendo possível ter apenas um nome de empresa vinculado a um mesmo CNPJ.</td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Administrador do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF4.1</b></td>
      <td>Para incluir um fornecedor, o administrador deve fornecer ao sistema o CNPJ e nome da empresa.</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF4.2</b></td>
      <td>O CNPJ é único para um mesmo nome de empresa.</td>
    </tr>
    <tr>
      <td><b>RNF4.3</b></td>
      <td>Na tela de inclusão de fornecedores haverá uma lista com todos os funcionários registrados.</td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td>-</td>
    </tr>
  </tbody>


<table>
  <thead>
    <tr>
      <th><b>RF5</b></th>
      <th><b>Incluir cliente</b></th>
    </tr>
  <thead>
  <tbody>
    <tr>
      <td colspan="2">O cliente será incluído pelo administrador fornecendo ao sistema seu CPF e nome. Um cliente pode ter apenas um CPF.</td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Administrador do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF5.1</b></td>
      <td>Para incluir um cliente, o administrador deve fornecer ao sistema seu CPF e nome.</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF5.2</b></td>
      <td>Um cliente pode ter apenas um CPF.</td>
    </tr>
    <tr>
      <td><b>RNF5.3</b></td>
      <td>Na tela de inclusão de clientes haverá uma lista com todos os funcionários registrados.</td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td>-</td>
    </tr>
  </tbody>


<table>
  <thead>
    <tr>
      <th><b>RF6</b></th>
      <th><b>Consultar estoque</b></th>
    </tr>
  <thead>
  <tbody>
    <tr>
      <td colspan="2">Na tela inicial haverá uma lista com todos os produtos do estoque e também haverá uma opção para pesquisar itens individualmente por código ou nome. Caso o item não exista, uma mensagem de erro deve ser exibida.</td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Administrador do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF6.1</b></td>
      <td>Uma lista com todos os produtos do estoque será exibida na tela inicial.</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF6.2</b></td>
      <td>Os itens podem ser pesquisados por seu código ou nome.</td>
    </tr>
    <tr>
      <td><b>RNF6.3</b></td>
      <td>Se o item não existir, uma mensagem de erro deve ser exibida.</td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td>RF1, RF3</td>
    </tr>
  </tbody>


<table>
  <thead>
    <tr>
      <th><b>RF7</b></th>
      <th><b>Consultar pedido</b></th>
    </tr>
  <thead>
  <tbody>
    <tr>
      <td colspan="2">Na tela de pedidos haverá uma lista com os pedidos e também haverá uma opção para pesquisar pedidos individualmente por número de pedido. Caso o número de pedido seja inválido, uma mensagem de erro deve ser exibida.</td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Administrador do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF7.1</b></td>
      <td>Os pedidos podem ser consultados apenas por seu número de pedido.</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF7.2</b></td>
      <td>Se o número de pedido foi inválido, uma mensagem de erro deve ser exibida.</td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td>RF2, RF3</td>
    </tr>
  </tbody>
</table>

### Caso de uso

![Sicone UC](https://github.com/dekxside/StockpileDrySlept/blob/master/Misc/Sicone%20UC.png)