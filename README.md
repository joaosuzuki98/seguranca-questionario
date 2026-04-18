# Exercícios de Segurança

---

## Questão 1
**Defina Defesa em Profundidade e explique como ela evita que uma única falha derrube o sistema.**

Defesa em Profundidade é uma estratégia de segurança que consiste em aplicar múltiplas camadas independentes de proteção ao longo de um sistema. A ideia central é que, se uma camada for comprometida, as demais continuam funcionando como barreiras adicionais.

Por exemplo, uma aplicação web pode contar com: firewall de rede, WAF (Web Application Firewall), autenticação multifator, controle de acesso baseado em papéis (RBAC) e criptografia de dados em repouso. Se o firewall for bypassado, o WAF ainda bloqueia requisições maliciosas; se o WAF falhar, a autenticação impede o acesso não autorizado. Nenhuma falha isolada é suficiente para derrubar toda a defesa.

---

## Questão 2
**O que é o Princípio do Menor Privilégio e como ele é aplicado no acesso a bancos de dados?**

O Princípio do Menor Privilégio determina que cada usuário, processo ou sistema deve ter apenas as permissões estritamente necessárias para realizar suas funções, nada além disso.

No contexto de bancos de dados, a aplicação prática inclui:
- Criar usuários de banco específicos por serviço (ex.: usuário de leitura para relatórios, usuário de escrita para a API).
- Negar permissões de `DROP`, `ALTER` ou acesso a tabelas sensíveis para usuários comuns.
- Utilizar stored procedures para encapsular operações críticas, removendo acesso direto às tabelas.
- Revogar permissões não utilizadas periodicamente.

Isso limita o impacto de credenciais comprometidas ou de injeções de SQL.

---

## Questão 3
**Explique o conceito de Superfície de Ataque e dê três exemplos de como reduzi-la.**

A Superfície de Ataque é o conjunto de todos os pontos de entrada e saída de um sistema que podem ser explorados por um agente malicioso: portas abertas, APIs expostas, formulários, serviços em execução, etc.

Três formas de reduzir a superfície de ataque:

1. Desabilitar serviços e portas não utilizados: ex.: desligar serviços de FTP, Telnet ou SSH em servidores que não os necessitam.
2. Remover dependências e bibliotecas desnecessárias: cada pacote adicional é um potencial vetor de vulnerabilidade.
3. Restringir endpoints de API: expor apenas os endpoints necessários, aplicando autenticação e versionamento, e removendo rotas de debug em produção.

---

## Questão 4
**Por que a Segurança por Obscuridade é considerada uma má prática isoladamente?**

Segurança por Obscuridade é a prática de proteger um sistema escondendo detalhes de sua implementação (ex.: ocultar a versão do software, usar nomes de rotas não óbvios, não documentar a arquitetura).

Ela é considerada uma má prática quando usada como única linha de defesa pelos seguintes motivos:
- Não elimina vulnerabilidades: apenas as esconde temporariamente. Se um atacante descobrir o segredo, toda a proteção desaparece.
- A obscuridade pode ser revertida: por engenharia reversa, vazamento de informações ou simples enumeração.
- Viola o Princípio de Kerckhoffs: um sistema seguro deve ser seguro mesmo que tudo sobre ele, exceto a chave, seja público.

Obscuridade pode ser usada como camada adicional, mas nunca como substituta de controles reais de segurança.

---

## Questão 5
**O que são Fronteiras de Confiança e por que são cruciais no design de microsserviços?**

Fronteiras de Confiança são limites lógicos ou físicos que separam zonas com diferentes níveis de confiança dentro de um sistema. Dados que cruzam essas fronteiras devem ser validados, autenticados e, quando necessário, criptografados.

Em arquiteturas de microsserviços, sua importância é crítica porque:
- Cada serviço é um componente independente que pode ser comprometido isoladamente.
- A comunicação entre serviços ocorre pela rede (frequentemente HTTP/gRPC), que é um canal sujeito a interceptação ou falsificação.
- Sem fronteiras bem definidas, um serviço comprometido pode propagar o ataque lateralmente para toda a plataforma.

Boas práticas incluem: uso de mTLS entre serviços, tokens de autenticação (JWT/OAuth), service mesh com políticas de acesso e validação de entrada em cada serviço receptor.

---

## Questão 6
**Diferencie Fail-Safe de Fail-Open com um exemplo de firewall.**

Fail-Safe: em caso de falha, o sistema assume o estado mais seguro, bloqueando tudo. No exemplo do firewall, se ele travar, todo o tráfego é bloqueado por padrão. É preferível em sistemas onde segurança tem prioridade sobre disponibilidade, como redes corporativas e sistemas bancários.

Fail-Open: em caso de falha, o sistema permite a passagem, priorizando disponibilidade. No exemplo do firewall, se ele travar, todo o tráfego é liberado para não interromper o serviço. Pode ser aceitável em cenários onde a interrupção é intolerável, mas representa um risco de segurança significativo.

---

## Questão 7
**Como o Sandboxing auxilia na proteção contra vulnerabilidades de Dia Zero?**

Sandboxing é a técnica de executar código ou processos em um ambiente isolado e controlado, com acesso restrito aos recursos do sistema (sistema de arquivos, rede, memória de outros processos).

Sua contribuição contra vulnerabilidades de Dia Zero é:
- Contenção do dano: mesmo que o código malicioso explore uma vulnerabilidade desconhecida, ele fica confinado ao sandbox e não consegue acessar recursos críticos do sistema hospedeiro.
- Observabilidade: comportamentos suspeitos dentro do sandbox podem ser monitorados e analisados sem risco real.
- Tempo de resposta: enquanto um patch não é liberado, o sandbox funciona como barreira efetiva.

Exemplos práticos: navegadores modernos executam cada aba em um processo sandboxado; antivírus executam arquivos suspeitos em ambientes virtuais para análise.

---

## Questão 8
**Qual a relação entre o Princípio da Simplicidade e a segurança do código?**

O Princípio da Simplicidade defende que sistemas e códigos devem ser projetados da forma mais simples possível para cumprir sua função.

Sua relação com segurança é direta:
- Código complexo é mais difícil de auditar: quanto mais linhas, dependências e abstrações, maior a probabilidade de vulnerabilidades passarem despercebidas em revisões de código ou testes.
- Maior superfície de ataque: funcionalidades desnecessárias introduzem vetores adicionais de exploração.
- Dificuldade de manutenção: código complexo é mais difícil de corrigir quando uma vulnerabilidade é descoberta.

---

## Questão 9
**O que é Egress Filtering e qual sua função em uma arquitetura de defesa?**

Egress Filtering é o controle e filtragem do tráfego de saída de uma rede ou sistema, em contraste com o ingress filtering (controle do tráfego de entrada).

Sua função em uma arquitetura de defesa inclui:
- Detectar e bloquear exfiltração de dados: impede que dados sensíveis sejam enviados para servidores externos não autorizados.
- Interromper comunicação de malware: muitos ataques dependem de command-and-control; o egress filtering bloqueia essa comunicação de saída.
- Limitar o raio de explosão de um comprometimento: mesmo que um host interno seja infectado, ele não consegue se comunicar livremente com o exterior.

---

## Questão 10
**Descreva o modelo Zero Trust e sua principal mudança de paradigma.**

O modelo Zero Trust é uma abordagem de segurança baseada no princípio "nunca confie, sempre verifique". Nenhuma entidade, seja usuário, dispositivo ou serviço, é considerada confiável por padrão, independentemente de estar dentro ou fora do perímetro da rede corporativa.

### Principal mudança de paradigma

Enquanto o modelo tradicional baseado em perímetro confia em quem está dentro da rede, realiza verificação apenas na entrada e permite movimento lateral interno, o Zero Trust desconfia de todos (internos e externos), exige verificação contínua em cada acesso e aplica micro-segmentação para limitar o movimento lateral. A VPN como solução central de acesso remoto dá lugar à identidade e ao contexto como base para qualquer decisão de acesso.

### Pilares do Zero Trust
1. Verificação explícita: autenticar e autorizar sempre, com base em identidade, dispositivo, localização e comportamento.
2. Menor privilégio: acesso just-in-time e just-enough-access.
3. Assumir a violação: projetar o sistema como se o atacante já estivesse dentro, minimizando o impacto.