# home-UDH1-description

> [!IMPORTANT]
> Antes de clonar ou utilizar este repositório, leia obrigatoriamente o repositório [`home-UDH1-guide`](https://github.com/UnipDroidians-Robotics-Team/home-UDH1-guide.git).
>
> O guia contém a estrutura correta do workspace, a configuração do ambiente, as dependências e as instruções necessárias para trabalhar com a plataforma UDH1.
>
> **Não clone este repositório antes de concluir as instruções apresentadas no guia.**

## Descrição

Este repositório contém o pacote ROS 2 responsável pela descrição física e visual da plataforma robótica UDH1.

O pacote reúne:

- modelo URDF do robô;
- links e juntas da base, rodas, caster, LIDAR, câmera e notebook;
- propriedades visuais, de colisão e inércia;
- configuração de visualização no RViz;
- configurações de simulação e plugins do Gazebo;
- launch file para publicação do modelo e abertura do RViz.

Este é um repositório privado destinado ao uso interno da equipe UnipDroidians.

## Estrutura do repositório

```text
home-UDH1-description/
├── launch/
│   └── display.launch.py
├── rviz/
│   └── udh1_config.rviz
├── urdf/
│   └── udh1.urdf
├── .gitignore
├── CMakeLists.txt
├── package.xml
└── README.md
```

O nome interno do pacote ROS 2 permanece:

```text
udh1_description
```

## Arquivos principais

| Arquivo                    | Função                                                                |
| -------------------------- | --------------------------------------------------------------------- |
| `urdf/udh1.urdf`           | Define a estrutura, os componentes e as propriedades físicas do UDH1. |
| `launch/display.launch.py` | Inicia o `robot_state_publisher` e abre o modelo no RViz.             |
| `rviz/udh1_config.rviz`    | Armazena a configuração de visualização utilizada no RViz.            |

## Requisitos

O ambiente deve estar preparado conforme o `home-UDH1-guide`.

Principais dependências:

- Ubuntu 22.04;
- ROS 2 Humble;
- `ament_cmake`;
- `robot_state_publisher`;
- RViz 2;
- Gazebo e `gazebo_ros` para simulação.

## Clonagem

> [!WARNING]
> Antes de executar o clone, confirme que todas as instruções do `home-UDH1-guide` foram concluídas.

```bash
cd ~/UnipDroidian/Home/UDH1/src
git clone https://github.com/UnipDroidians-Robotics-Team/home-UDH1-description.git
```

## Compilação

Na raiz do workspace:

```bash
cd ~/UnipDroidian/Home/UDH1
colcon build --packages-select udh1_description --symlink-install
source install/setup.bash
```

## Execução

Para publicar a descrição do robô e abrir o RViz:

```bash
ros2 launch udh1_description display.launch.py
```

## Observações

- O frame fixo utilizado na configuração atual do RViz é `odom`.
- O modelo publica a descrição pelo tópico `/robot_description`.
- Alterações no URDF devem ser verificadas no RViz antes do merge.
- Os nomes de links, juntas e frames não devem ser alterados sem revisar os demais pacotes do UDH1.
- Os parâmetros de simulação do Gazebo estão definidos no próprio arquivo `udh1.urdf`.

## Contribuição

As alterações devem seguir o fluxo de branches, commits e Pull Requests definido no `CONTRIBUTING.md` da organização.

Não faça alterações diretamente na branch `main`.

## Repositórios relacionados

- [`home-UDH1-guide`](https://github.com/UnipDroidians-Robotics-Team/home-UDH1-guide.git)
- [`home-UDH1-bringup`](https://github.com/UnipDroidians-Robotics-Team/home-UDH1-bringup.git)
- [`home-UDH1-firmware`](https://github.com/UnipDroidians-Robotics-Team/home-UDH1-firmware.git)
- [`home-UDH1-teleop`](https://github.com/UnipDroidians-Robotics-Team/home-UDH1-teleop.git)
- [`home-UDH1-navigation`](https://github.com/UnipDroidians-Robotics-Team/home-UDH1-navigation.git)
- [`home-UDH1-interaction`]()
