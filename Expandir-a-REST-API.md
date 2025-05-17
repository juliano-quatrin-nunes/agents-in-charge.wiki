# Sobre

Documentação para compreender a implementação em Node-RED e replicar o que foi desenvolvido para as outras bancadas presentes no laboratório LAI.

---

# Flows

O projeto foi desenvolvido com base na ideia de um "flow" do Node-RED para cada bancada. Atualmente, há um flow dedicado à bancada **Separating**, sendo cada flow responsável por hospedar a API REST que se comunica diretamente com a respectiva bancada.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/public/IMG-20241210-WA0014.jpg?raw=true)

A API implementada possui apenas requisições **GET** e **POST**:

- **GET**: Localizadas na coluna esquerda da imagem, essas requisições retornam os estados dos sensores presentes na bancada.
- **POST**: Utilizadas para alterar os estados dos atuadores na bancada.

Após realizada a requisição, é chamado um bloco de função **"Check program"**, que verifica se o programa necessário para que a API funcione está carregado no CLP da bancada de interesse. Em seguida, a resposta é enviada.

Existe também uma rota especial para o **thing description**, que fica armazenado na própria REST API e é distribuído ao agente através de sua própria rota.

Os blocos **Client-Read** e **Client-Write** são parte da biblioteca utilizada para se comunicar com OPC-UA. Eles são responsáveis por ler e escrever diretamente nas memórias do CLP.

---

# GET e POST

Para adicionar um novo **GET** ou **POST** para um sensor ou atuador, basta duplicar um dos blocos existentes e configurá-lo com os endereços apropriados. Esses endereços podem ser encontrados no CLP da bancada usando o **TIA-PORTAL**.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/public/IMG-20241210-WA0018.jpg?raw=true)

A imagem acima mostra a configuração de uma requisição **GET**, que segue o mesmo formato de um **POST**. Na configuração, é necessário especificar:

- A URL da requisição.
- O `node_id`, que corresponde ao endereço do sensor ou atuador de interesse.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/public/IMG-20241210-WA0015.jpg?raw=true)
![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/public/IMG-20241210-WA0016.jpg?raw=true)

As imagens acima mostram o subflow dos blocos de **GET** e **POST**, respectivamente. Ambos possuem um bloco de **"Authorize"** que verifica um token salvo em variável de ambiente, tornando a API mais segura para que apenas requisições com o token correto sejam aceitas.

Para o flow do **POST**, existe uma validação do payload (input do usuário), que verifica se os dados enviados na requisição são consistentes e compatíveis com a lógica desenvolvida.

---

# Authorize

O fluxo do bloco **"Authorize"** pode ser visto na imagem abaixo:

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/public/IMG-20241210-WA0017.jpg?raw=true)

Esse bloco utiliza a variável de ambiente chamada API_AUTHORIZATION_TOKEN, que deve ser definida no arquivo `.env`, na raiz do diretório do projeto. Para que a API funcione adequadamente, é necessário passar o parâmetro `Authorization` no header da requisição HTTP, contendo exatamente o mesmo token definido nessa variável de ambiente.

O objetivo desse tipo de autenticação é manter a API segura para que clientes mal intencionados não possam acessar ou alterar o estado dos componentes da bancada LAI apenas tendo o _endpoint_ e o _host_ corretos.