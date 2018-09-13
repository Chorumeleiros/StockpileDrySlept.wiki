### Requisitos de usuário

1. Para a inclusão de novos produtos é necessário, primeiramente, checar se já existe em sistema através de seu código ou nome. Caso não exista, deve ser fornecido nome, código, descrição e quantidade. Caso exista, apenas a quantidade será inserida.
2. Durante a inclusão de produtos no estoque será necessário selecionar o fornecedor em uma lista.
3. Se houver a necessidade de incluir novos fornecedores, poderá ser feito através do perfil do administrador do sistema fornecendo CNPJ e nome da empresa.
4. O estoque mostrará apenas a lista de produtos, as opções para incluí-los e pesquisá-los e de pedido.
5. Para a saída de produtos é necessário fornecer seus códigos ou nomes e quantidades e selecionar o cliente em uma lista. 
6. Se houver a necessidade  de incluir o cliente, poderá ser feito através do perfil do administrador do sistema fornecendo CPF e nome do cliente.
7. Os itens só serão deduzidos do estoque após o pedido ser finalizado.
8. Após ser gerado, o pedido poderá ser consultado por número ou através de uma lista.
9. O acesso ao sistema é feito através do ID e senha do funcionário, cadastrado pelo administrador do sistema.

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
      <td colspan="2"> </td>
    </tr>
    <tr>
      <td><b>Ator</b></td>
      <td>Usuário do sistema</td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF1.1</b></td>
      <td> </td>
    </tr>
    </tr>
    <tr>
      <td><b>RNF1.2</b></td>
      <td> </td>
    </tr>
    <tr>
      <td><b>RNF1.3</b></td>
      <td> </td>
    </tr>
    <tr>
      <td><b>RNF1.4</b></td>
      <td> </td>
    </tr>
    <tr>
      <td><b>RNF1.5</b></td>
      <td> </td>
    </tr>
    <tr>
      <td><b>RNF1.6</b></td>
      <td> </td>
    </tr>
    <tr>
      <td><b>Dependências</b></td>
      <td> </td>
    </tr>
  </tbody>
</table>

### Requisitos descritivos

Antes de qualquer ação dentro do sistema de estoque, o funcionário deve acessá-lo com seu ID e senha, previamente cadastrados pelo administrador do sistema. Após o acesso, a tela de estoque exibirá uma lista com os itens e suas respectivas quantidades e a opção pedido, onde é possível gerar e consultar o pedido. Na tela de consulta de pedido, uma lista com números de pedidos aparecerá, podendo ser consultada também por um número específico de pedido. Na tela de pedido, para incluir um produto na lista, o mesmo pode ser pesquisado por código ou nome e também deve ser selecionado em uma lista o cliente. O número de pedido será atribuído automaticamente pelo sistema. Os itens só serão deduzidos do estoque após a finalização do pedido. 	Os clientes e fornecedores serão cadastrados apenas pelo administrador do sistema.