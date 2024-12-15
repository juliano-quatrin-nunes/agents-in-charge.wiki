# Sobre

Documentação para compreender a implementação em node-red e replicar o que foi desenvolvido para as outras bancadas presentes no laboratório LAI

---

# Flows

O projeto foi desenvolvido com base na ideia de um "flow" do Node-RED para cada bancada. Atualmente, há um flow dedicado à bancada Separating, sendo cada flow responsável por hospedar a API REST que se comunica diretamente com a respectiva bancada.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/IMG-20241210-WA0014.jpg?raw=true)


A API implementada possui apenas requisições GET e POST:

 * GET: Localizadas na coluna esquerda da imagem, essas requisições retornam os estados dos sensores presentes na bancada.
 * POST: Utilizadas para alterar os estados dos atuadores na bancada.

Para adicionar um novo GET ou POST para um sensor ou atuador, basta duplicar um dos blocos existentes e configurá-lo com os endereços apropriados. Esses endereços podem ser encontrados no CLP da bancada usando o TIA-PORTAL.

![Texto alternativo](https://github.com/juliano-quatrin-nunes/agents-in-charge/blob/main/IMG-20241210-WA0018.jpg?raw=true)

A imagem acima mostra a configuração de uma requisição GET, que segue o mesmo formato de um POST. Na configuração, é necessário especificar:

 * A URL da requisição.
 * O node_id, que corresponde ao endereço do sensor ou atuador de interesse.


