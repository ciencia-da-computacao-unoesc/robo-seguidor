# Firmware — robô seguidor

Firmware para a placa **Stellaris LaunchPad LM4F120XL**, com microcontrolador **LM4F120H5QR**, para um robô que pode seguir ou ser controlado por uma pessoa.

## Modos de operação

- **Seguidor de objetos:** usa sensores voltados para o frente para corrigir a direção e acompanhar o percurso.
- **Controle manual:** recebe comandos de uma interface humana, como um controle conectado por UART ou por um módulo sem fio compatível.

Os sensores e motores devem ser conectados por circuitos apropriados: não ligue motores diretamente aos pinos do microcontrolador. A interface de controle, a seleção do modo e o mapeamento de pinos dependem do hardware e da implementação do projeto.

## Compilação e gravação

Abra o projeto na ferramenta de desenvolvimento configurada para o **LM4F120H5QR** (por exemplo, Code Composer Studio), compile e grave a imagem usando o depurador integrado da LaunchPad. Instale e configure as bibliotecas de suporte exigidas pelo projeto, como o **StellarisWare**. Consulte os arquivos do projeto para os comandos de compilação, dependências e configuração de pinos específicos.

## Teste seguro

Verifique a alimentação e a polaridade dos sensores e dos motores antes de ligar. Faça os primeiros testes com as rodas suspensas e mantenha um meio de desligar a alimentação acessível.
