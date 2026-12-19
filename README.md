# Ilha Medieval · Realidade virtual com Unity e Meta XR

Uma ilha rochosa com um cais de madeira, uma construção medieval e dois objetos que o visitante pode manipular em realidade virtual. Desenvolvi a cena na Unity como atividade de **Metaverso Avançado** da capacitação em Web3.

[![Vista da ilha no editor da Unity, com o cais à direita e a construção medieval ao centro](Ilha.png)](Ilha.png)

[Cena principal](Assets/Scenes/Ilha.unity) · [Modelos 3D](Assets/Modelos%203d/) · [Configuração XR](Assets/XR/) · [Dependências](Packages/manifest.json)

## Interação na cena

O exercício combina composição de cenário e interação com objetos 3D. A cena contém um conjunto de câmeras do Meta XR, rastreamento das mãos e dos controles esquerdo e direito e componentes do Interaction SDK.

| Objeto | Nome na hierarquia da Unity | O que verificar |
| --- | --- | --- |
| Machado | `Axe` | Selecionar, levantar, girar e soltar o objeto |
| Maça medieval | `Medieval_morgenstern_low2 scene` | Repetir a manipulação e comparar a orientação do objeto na mão |

Os dois objetos têm o componente `Oculus.Interaction.Grabbable` habilitado. A configuração está na própria cena. Para estudar como a interação foi montada, selecione cada objeto na janela **Hierarchy** e examine os componentes no **Inspector**.

## Como abrir o projeto

1. Clone o repositório ou extraia o ZIP completo. Mantenha as pastas `Assets`, `Packages` e `ProjectSettings` juntas.
2. No Unity Hub, adicione a pasta raiz do projeto e abra com a versão **6000.3.13f1**, registrada em [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt).
3. Aguarde a importação dos recursos e a resolução dos pacotes. Confira o **Console** antes de iniciar a reprodução.
4. Na janela **Project**, abra `Assets/Scenes/Ilha.unity`. Use a aba **Scene** para inspecionar o ambiente sem precisar iniciar uma sessão de realidade virtual.
5. Para testar a manipulação, configure o dispositivo ou simulador XR e entre no modo **Play**. Confira o rastreamento das mãos ou dos controles antes de testar os objetos.

Para gerar uma build, confira se o perfil ativo inclui `Ilha.unity` como primeira cena. A [lista global de cenas](ProjectSettings/EditorBuildSettings.asset) aponta para essa cena.

## Versões do projeto

| Componente | Versão |
| --- | --- |
| Unity Editor | 6000.3.13f1 |
| Meta XR All-in-One SDK | 201.0.0 |
| Universal Render Pipeline | 17.3.0 |
| Input System | 1.19.0 |
| Unity OpenXR | 1.16.1 |
| Unity Meta OpenXR | 2.5.0 |

As versões podem ser consultadas no [manifesto](Packages/manifest.json) e no [registro de dependências resolvidas](Packages/packages-lock.json).

## Testes e limitações

Durante o desenvolvimento, encontrei dificuldades de configuração e compatibilidade com o Meta XR Simulator. Ajustei os pacotes e fiz testes alternativos no editor da Unity.

A revisão do repositório confirmou as referências da cena e os componentes de interação nos dois objetos. A execução no simulador e em um headset ainda precisa ser conferida após a alteração da lista de cenas.

## Autor

[Tiago Lauriano Copelli](https://github.com/tiagocopelli)
