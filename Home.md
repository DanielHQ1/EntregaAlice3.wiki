Nome: Daniel Henrique Carvalho RA:10736657 

1)
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/c5eb305c-945b-465c-9065-58fdca0505d3" />

2) O primeiro passo para planejar a implementação no Alice foi pensar quais objetos do meu Alice seriam interativos e quais seriam estáticos. Os objetos interativos, de acordo com o storyboard, são os personagens envolvidos na história: um humano que está preparando uma documentação e Deus em forma humanoide. Para os objetos inanimados, temos alguma forma de representar uma documentação e algumas nuvens para o cenário.

Implementando isso em um programa orientado a objetos, como o Alice é orientado a objetos, precisamos pensar em alguma forma de reutilizar classes e métodos já criados anteriormente. Devido ao fato de Deus em forma humanoide e a pessoa que prepara a documentação pertencerem à mesma classe mais alta, sendo ela Person, podemos desenvolver métodos em uma classe para que a outra possa aproveitá-los através da herança. A seguir, está o diagrama de classes desenvolvido para essa implementação.

A Person é a classe que possui métodos que as outras duas classes herdam. Porém, como utilizaremos algumas mudanças no método andar() para a AdultPerson, coloquei esse método novamente no diagrama para ela, indicando o uso do polimorfismo.

<img width="605" height="414" alt="image" src="https://github.com/user-attachments/assets/0060d22d-eeec-43ae-bc6b-3c7b663b7716" />

3) Link do alice: https://github.com/DanielHQ1/EntregaAlice3/blob/main/Alice_Project.a3p

4)Link do video no youtube: https://youtu.be/KFdavQzABJU

