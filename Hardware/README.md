# Hardware do robô seguidor

Esta pasta reúne os projetos eletrônicos do robô seguidor desenvolvidos no KiCad.

## Projetos

- `hardware/hardware.kicad_pro` — projeto principal da eletrônica.
- `hardware/hardware.kicad_sch` — diagrama esquemático principal.
- `hardware/hardware.kicad_pcb` — projeto da placa de circuito impresso.
- `hardware/ponte-H_dupla/ponte-H_dupla.kicad_pro` — projeto do acionamento dos motores.
- `hardware/ponte-H_dupla/ponte-H_dupla.kicad_sch` — esquemático da ponte H dupla.
- `hardware/ponte-H_dupla/ponte-H_dupla.kicad_pcb` — layout da ponte H dupla.
- `folha.kicad_wks` — folha de desenho usada nos esquemas.

## Projeto principal

O projeto principal contém conectores para a interface elétrica do conjunto. Os sinais usam os níveis:

- `+3.3V` / `+3V3` — alimentação de 3,3 V;
- `+5V` — alimentação de 5 V;
- `GND` — referência comum.

Antes da montagem, confira os conectores e os pinos da LaunchPad utilizados no esquema e no arquivo de layout.

## Ponte H dupla

O projeto `ponte-H_dupla` apresenta um circuito de acionamento com:

- duas pontes H completas para controlar os dois motores;
- ponte H da frente construída com transistores TIP41/TIP42C;
- ponte H de trás construída com transistores TIP122/TIP127;
- alternativa para a ponte de trás com transistores TIP31/TIP32, caso os TIP122/TIP127 não estejam disponíveis;
- transistor BC548 para a etapa de controle;
- resistores de 330 Ω, 2,2 kΩ e 10 kΩ;
- diodos 1N4007 para proteção contra retorno de corrente;
- alimentação separada de `VCC` e referência `Earth/GND`.

O firmware deve fornecer sinais compatíveis com a tensão e a polaridade de entrada do circuito. Não confie apenas no diagrama para dimensionar o acionamento: verifique corrente, tensão, dissipação térmica e isolamento antes de alimentar os motores.

## Abrir e editar

Instale uma versão recente do KiCad compatível com os arquivos do projeto e abra o arquivo `.kicad_pro` correspondente. Os diretórios `.history` são criados pelo KiCad para armazenar histórico local e não fazem parte do circuito.

## Considerações elétricas

- Nunca conecte motores ou atuadores diretamente aos pinos da LaunchPad.
- Use fonte externa adequada para os motores e mantenha uma alimentação comum com o circuito de controle.
- Coloque capacitores e proteções de acordo com a demanda real dos motores.
- Verifique polaridade, aterramento, nível lógico e corrente máxima de cada etapa.
- Confirme a pinagem da placa antes de fabricar ou soldar a PCI.

## Teste seguro

1. Revise o esquemático e a lista de componentes.
2. Verifique a continuidade e possíveis curto-circuitos antes de energizar.
3. Comece com os motores desconectados ou com as rodas suspensas.
4. Teste separadamente as alimentações de lógica e potência.
5. Use uma fonte limitada em corrente e mantenha um meio rápido de desligar a alimentação.
