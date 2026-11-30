# Arquitetura Modular de Abstração de Hardware

![Arquitetura e Core Contracts](https://img.shields.io/badge/Arquitetura%20e%20Core%20Contracts-Conclu%C3%ADdo-2ea44f?style=flat-square)
![Mapeamento de Hardware e MCU Adapters](https://img.shields.io/badge/Mapeamento%20de%20Hardware%20e%20MCU%20Adapters-Em%20andamento-1f6feb?style=flat-square)
![MCU Composition e Integração](https://img.shields.io/badge/MCU%20Composition%20e%20Integra%C3%A7%C3%A3o-Planejado-6e7781?style=flat-square)
![Validação entre MCUs](https://img.shields.io/badge/Valida%C3%A7%C3%A3o%20entre%20MCUs-Planejado-6e7781?style=flat-square)

> [!NOTE]
> Looking for the English version? [Read it here](../README.md).

A Modular Hardware Abstraction Architecture (**MHAA**) é um estudo arquitetural em C++ voltado para software embarcado. O projeto explora uma abordagem modular e em camadas para abstração de hardware e portabilidade em nível de código-fonte entre microcontroladores compatíveis.

O projeto estuda como conceitos arquiteturais estabelecidos, templates de C++ e interfaces com funções virtuais puras podem trabalhar em conjunto para criar APIs reutilizáveis de periféricos, mantendo explícitos os detalhes específicos de cada hardware.

## Objetivos

- **Abstração de hardware em camadas:** organizar o software desde as definições específicas de hardware e os adapters de MCU, passando pelos Peripheral Contracts e módulos reutilizáveis do Core, até as APIs da aplicação.
- **Compatibilidade entre microcontroladores:** explorar a portabilidade em nível de código-fonte entre microcontroladores que disponibilizam capacidades compatíveis.
- **Componentes reutilizáveis:** manter funcionalidades comuns de periféricos em módulos independentes do Core, com Peripheral Contracts claramente definidos.
- **Abstração híbrida em C++:** combinar templates e interfaces virtuais puras, utilizando especialização em tempo de compilação e polimorfismo em tempo de execução quando cada abordagem for adequada.
- **Dependências bem definidas:** separar as implementações específicas de hardware das funcionalidades reutilizáveis e tornar explícita a composição dos componentes.

## Arquitetura

```mermaid
graph TD
    APP[Application] --> COMPOSITION[MCU Composition Layer]
    COMPOSITION --> CORE[Core]
    COMPOSITION --> ADAPTER[MCU Adapter]
    CORE --> CONTRACT[Peripheral Contract]
    ADAPTER --> CONTRACT
    ADAPTER --> HW[Hardware Definitions]
```

> [!NOTE]
> As setas representam dependências de código, não uma sequência de etapas em tempo de execução. O Core e o MCU Adapter dependem do mesmo Peripheral Contract. O Peripheral Contract define um limite de abstração, não um objeto separado pelo qual toda operação precisa passar.

### Componentes

| Componente | Responsabilidade |
|---|---|
| **Application** | Contém a lógica do firmware e utiliza as APIs disponíveis no Core. |
| **MCU Composition Layer** | Atua como Composition Root, selecionando o MCU-alvo, instanciando os módulos Core e os MCU Adapters necessários e conectando suas dependências para compor a interface do MCU disponibilizada à aplicação. |
| **Core** | Fornece operações reutilizáveis de periféricos sem depender dos registradores do MCU. |
| **Peripheral Contract** | Define a interface e o comportamento esperado das implementações de um periférico. |
| **MCU Adapters** | Implementam Peripheral Contracts para um microcontrolador específico. |
| **Hardware Definitions** | Descrevem registradores, pinos, mapeamentos e capacidades específicas do hardware. |

## Fundamentos de Projeto

A MHAA combina seis conceitos arquiteturais estabelecidos:

| Conceito | Papel na MHAA |
|---|---|
| **Arquitetura em Camadas (Layered Architecture)** | Separa a lógica da aplicação, a composição, as funcionalidades reutilizáveis, os Peripheral Contracts e o código específico de hardware. |
| **Portas e Adaptadores (Ports and Adapters)** | Utiliza os Peripheral Contracts como portas e as implementações específicas de cada MCU como adapters. |
| **SOLID** | Orienta a definição de responsabilidades, o projeto de interfaces, a substituibilidade e a direção das dependências. |
| **Camada de Abstração de Hardware (Hardware Abstraction Layer - HAL)** | Fornece APIs consistentes para as capacidades de hardware suportadas por cada microcontrolador-alvo. |
| **Raiz de Composição (Composition Root)** | Centraliza a seleção do MCU-alvo e a composição das dependências na MCU Composition Layer. |
| **Arquitetura Modular (Modular Architecture)** | Organiza as funcionalidades em componentes independentes, incluindo módulos separados de Core e Peripheral Contracts. |

Esses são conceitos e práticas estabelecidos. A MHAA estuda como eles podem ser combinados e aplicados ao desenvolvimento de software embarcado em C++.


## Implementação e Validação

O projeto já conta com módulos básicos do Core e seus respectivos Peripheral Contracts para capacidades comuns de periféricos.

Atualmente, o desenvolvimento está concentrado no mapeamento das características de hardware dos microcontroladores selecionados e na implementação dos respectivos MCU Adapters.

Essa etapa envolve identificar registradores, pinos, mapeamentos e capacidades específicas de cada microcontrolador, desenvolvendo adapters que implementem os Peripheral Contracts e conectem as funcionalidades reutilizáveis do Core ao hardware correspondente.

Após essa etapa, o próximo objetivo será integrar os componentes por meio da MCU Composition Layer e avançar para a validação da arquitetura nas seguintes plataformas:

- **ATmega328P**
- **ATmega2560**
- **STM32**
- **RP2040**
- **ESP32**

> [!IMPORTANT]
> Essas são as plataformas previstas para desenvolvimento e validação. A inclusão de uma plataforma nesta lista não significa que seu adapter ou suporte completo de hardware já esteja implementado.

## Prioridades de Projeto

A clareza arquitetural e a portabilidade em nível de código-fonte orientam o desenvolvimento.

A MHAA explora uma abordagem híbrida para abstração em C++:

- **Templates** fornecem especialização em tempo de compilação quando isso é útil.
- **Interfaces virtuais puras** definem Peripheral Contracts em tempo de execução e permitem a substituição de implementações.
- **Módulos do Core** utilizam essas abstrações para manter o comportamento reutilizável dos periféricos independente de um MCU específico.

O uso de memória e a sobrecarga em tempo de execução continuam sendo considerações relevantes de projeto. Entretanto, evitar o paradigma orientado a objetos ou a chamada de funções virtuais não é um objetivo absoluto. O projeto avalia essas escolhas considerando clareza, modularidade e portabilidade.
