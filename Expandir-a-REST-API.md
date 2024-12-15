# Sobre

Documentação para compreender a implementação em node-red e replicar o que foi desenvolvido para as outras bancadas presentes no laboratório LAI

---

# Flows

O projeto foi desenvolvido com base na ideia de um "flow" do Node-RED para cada bancada. Atualmente, há um flow dedicado à bancada Separating, sendo cada flow responsável por hospedar a API REST que se comunica diretamente com a respectiva bancada.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/IMG-20241210-WA0014.jpg?raw=true)


A API implementada possui apenas requisições GET e POST:

 * GET: Localizadas na coluna esquerda da imagem, essas requisições retornam os estados dos sensores presentes na bancada.
 * POST: Utilizadas para alterar os estados dos atuadores na bancada.

Após realizada a requisição é chamado um bloco de função 'Check program' que checa se o programa necessário para que a API funcione está carregado no CLP da bancada de interesse, e após isso a resposta é enviada.

Existe também uma rota especial para o thing description, o qual fica armazenado na própria REST API e é distribuído ao agente através da sua própria rota. 

Os blocos de Client-Read e Client-Write são da biblioteca utilizada para se comunicar com OPC-UA. Eles são responsáveis por ler e escrever diretamente nas memórias do CLP.

---

# GET e POST

Para adicionar um novo GET ou POST para um sensor ou atuador, basta duplicar um dos blocos existentes e configurá-lo com os endereços apropriados. Esses endereços podem ser encontrados no CLP da bancada usando o TIA-PORTAL.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/IMG-20241210-WA0018.jpg?raw=true)

A imagem acima mostra a configuração de uma requisição GET, que segue o mesmo formato de um POST. Na configuração, é necessário especificar:

 * A URL da requisição.
 * O node_id, que corresponde ao endereço do sensor ou atuador de interesse.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/IMG-20241210-WA0015.jpg?raw=true)
![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/IMG-20241210-WA0016.jpg?raw=true)

As imagens acima mostram o subflow dos blocos de GET e POST, respectivamente. Ambos possuem um bloco de "Authorize" que verifica um token salvo em variável de ambiente, para tornar a API mais segura, de forma que apenas com o token correto a requisição vai funcionar.

Para o flow do POST existe uma validação do payload (input do usuário) que verifica se o que foi enviado na requisição faz sentido e é compatível com a lógica desenvolvida.

---

# Authorize

O fluxo do bloco de "Authorize" pode ser visto na imagem abaixo.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/IMG-20241210-WA0017.jpg?raw=true)



