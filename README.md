# Desafio-Kali-Medusa-Ataque
Exemplo de implementação para ataque teórico para o Bootcamp DIO-SANTANDER Cibersegurança 2025
Tudo começa com a configuração do ambiente de testes, usando a Oracle Virtual Machine para usar sistemas limpos e seguros para os testes.
Usando a Oracle VM usamos a distro do Kali-Linux e o Metasploitable 2, o primeiro é uma "suite" de ferramentas para exploração e hacking de redes e sistemas e o segundo é um ambiente de testes com vulnerabilidades propositalmente criadas para testar e aprender as habilidades de hack e estudar como atacar e como se proteger de vulnerabilidades e ataques cibernéticos.

Primeiro podemos mapear na rede e nos sistemas as vulnerabilidades possíveis, seus endereços e portas abertas a acesso externo, com os caminho mapeados podemos usar recursos como medusa para testar listas de usuários e senhas até encontrar a combinação correta, conhecido como Brute Force. Usos de engenharia social auxiliam a reduzir o tamanho das listas, tornando os ataques mais rápidos e efetivos,

Com o acesso bem sucedido, o uso do ftp e de equipamentos da mesma rede, que é usado para trafegar pela rede LAN, por exemplo, e acessar outros terminais vulneráveis, chamado de movimento lateral.

Formulários podem possuir vulnerabilidades, com o uso do Medusa e Brute Force, podem ser portas de acesso vulneráveis, se não forem construídos com encapsulamento e acessos restritos.

Usando o medusa é possível fazer enumeração dos acessos possíveis na rede e um ataque de password spraying é possível, sendo menos detectável que um brute force padrão e mais eficiente para encontrar usuários de senha fraca.