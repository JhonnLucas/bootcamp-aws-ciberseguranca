
# Princípios da Cibersegurança 🔐

> Anotações do curso **Princípios da Cibersegurança**, ministrado por Cassiano Peres (DIO – Tech Education Analyst).
>
> O conteúdo apresenta conceitos fundamentais, técnicas, ameaças e práticas utilizadas na área de cibersegurança.

## 1. Cibersegurança: o que é ?

A cibersegurança é um conjunto de ações e técnicas utilizadas para proteger sistemas, programas, redes e equipamentos contra invasões e ataques cibernéticos.

Seu principal objetivo é garantir que informações importantes não sejam expostas, roubadas ou violadas.

### Funções da cibersegurança

- Proteger softwares, hardwares e redes.
- Prevenir problemas relacionados à gestão de informações.
- Proteger dados armazenados.
- Evitar acessos não autorizados.
- Reduzir os riscos de ataques cibernéticos.

### Panorama da cibersegurança

De acordo com uma pesquisa da Netscout apresentada no material do curso, em 2022 o Brasil ocupava a segunda posição entre os países com mais ocorrências de ciberataques.

O levantamento citado registrava mais de 439 mil tentativas de invasões e ataques de negação de serviço distribuído (DDoS), ficando atrás apenas dos Estados Unidos.

**Observação:** esses números correspondem ao levantamento de 2022 apresentado pelo professor, não representam necessariamente o cenário atual.

### Tipos de cibersegurança

O curso apresenta cinco categorias:

**Segurança operacional**

Envolve as rotinas de proteção dos dados de uma organização, definindo quem pode acessar determinadas informações e quais níveis de acesso cada usuário possui.

**Segurança de rede**

Responsável por proteger a infraestrutura de rede contra acessos indevidos e ataques, como o DoS (Denial of Service).

**Segurança de aplicativos**

Busca proteger os softwares instalados em computadores e dispositivos móveis, implementando medidas de segurança durante o desenvolvimento e a utilização das aplicações.

**Recuperação de desastres**

Define procedimentos que uma organização utiliza para se recuperar de situações críticas, buscando reduzir os danos e restabelecer suas operações o mais rápido possível.

**Educação do usuário final**

Busca identificar e corrigir comportamentos de risco dos usuários que possam expor informações sensíveis ou comprometer a segurança de uma organização.

---

## 2. O que é Hacking ?

O termo hacking é frequentemente associado a invasões e atividades maliciosas, mas seu significado é mais amplo.

De forma geral, hacking envolve utilizar conhecimentos e técnicas para explorar, modificar ou comprometer sistemas de computadores, contas pessoais, redes e dispositivos digitais.

Entretanto, nem toda atividade relacionada ao hacking possui uma intenção maliciosa.

### O que é um hacker?

Um hacker é uma pessoa que utiliza seus conhecimentos técnicos e tecnológicos para compreender sistemas, explorar mecanismos e encontrar maneiras de solucionar desafios ou acessar recursos digitais.

### Hacker vs. Cracker

O curso apresenta a distinção entre hacker e cracker:

- **Hacker:** pessoa que utiliza conhecimentos técnicos para explorar sistemas e mecanismos tecnológicos. Suas atividades podem ter diferentes objetivos.
- **Cracker:** termo utilizado para identificar alguém que viola a segurança de sistemas ou redes de maneira maliciosa.

### Tipos de hackers

Os hackers podem ser classificados de acordo com suas intenções e a legalidade de suas atividades.

**Black Hat**

São pessoas que utilizam conhecimentos e tecnologias para fins maliciosos, como:

- Vazamento de dados.
- Comprometimento de sistemas.
- Extorsão.
- Acesso não autorizado a informações.

**White Hat**

Também conhecidos como hackers éticos, utilizam seus conhecimentos para identificar vulnerabilidades e proteger sistemas.

Suas atividades são realizadas com autorização, seguindo acordos, contratos e limites estabelecidos com a organização responsável.

**Grey Hat**

Representam uma categoria intermediária.

Podem identificar vulnerabilidades em sistemas ou softwares sem autorização prévia e, posteriormente, comunicar os problemas à organização, oferecendo possíveis soluções.

**Atenção:** identificar uma vulnerabilidade sem autorização não torna a atividade legal. A intenção de ajudar não substitui o consentimento do responsável pelo sistema.

### Legalidade

A autorização é um fator fundamental para determinar se uma atividade de segurança é legítima.

- Black Hat: atividades maliciosas e não autorizadas.
- White Hat: atividades autorizadas e realizadas dentro dos limites estabelecidos.
- Grey Hat: atividades que podem envolver testes sem autorização prévia, mesmo quando existe a intenção de comunicar as falhas.

### Técnicas de hacking apresentadas

O material apresenta algumas técnicas e vulnerabilidades importantes:

**Phishing**

Técnica de engenharia social utilizada para enganar pessoas e induzi-las a fornecer informações confidenciais, acessar links maliciosos ou realizar ações prejudiciais.

**DNS Spoofing**

Técnica que envolve falsificar ou manipular informações relacionadas ao DNS para direcionar usuários a destinos diferentes dos esperados.

**Roubo de Cookies**

Consiste na obtenção indevida de cookies de sessão ou outros dados armazenados pelo navegador, podendo permitir o comprometimento de contas e sessões autenticadas.

**XSS (Cross-Site Scripting)**

Vulnerabilidade que permite a execução de scripts maliciosos no navegador de usuários que acessam uma aplicação web vulnerável.

**SQL Injection**

Vulnerabilidade que ocorre quando entradas fornecidas pelo usuário são incorporadas de maneira insegura em consultas SQL, podendo permitir a manipulação indevida do banco de dados.

---

## 3. Principais tipos de ameaças

As ameaças cibernéticas podem atingir tanto sistemas e redes de computadores quanto as pessoas que fazem parte de uma organização.

Isso significa que a segurança não depende apenas de equipamentos e softwares, mas também dos comportamentos e cuidados dos usuários.

### Fontes de ataques

As ameaças podem surgir de diferentes lugares, pessoas e contextos.

Entre as possíveis fontes estão:

- Pessoas mal-intencionadas externas à organização.
- Pessoas internas que possuem acesso aos sistemas.
- Usuários que cometem erros ou adotam comportamentos inseguros.
- Sistemas e aplicações vulneráveis.
- Dispositivos e redes comprometidos.

### Tipos de ataques

O material apresenta uma etapa dedicada aos tipos de ataques cibernéticos e às suas fontes.

Entre os exemplos de técnicas e ameaças abordados no curso estão:

- Phishing.
- DNS Spoofing.
- Roubo de Cookies.
- XSS.
- SQL Injection.
- DoS e DDoS.

**DoS (Denial of Service)**

Ataque de negação de serviço que busca comprometer a disponibilidade de um sistema ou serviço, sobrecarregando seus recursos ou dificultando o acesso legítimo.

**DDoS (Distributed Denial of Service)**

É uma forma distribuída de ataque de negação de serviço, realizada a partir de múltiplas origens, com o objetivo de sobrecarregar um serviço ou infraestrutura.

### Impactos das ameaças

Os ataques cibernéticos podem provocar:

- Exposição de informações confidenciais.
- Comprometimento de sistemas.
- Interrupção de serviços.
- Prejuízos financeiros.
- Danos à reputação de organizações.
- Perda de dados importantes.

O crescimento da quantidade e da complexidade dos ataques também aumenta a necessidade de profissionais especializados em segurança da informação.

---

## 4. Boas práticas em cibersegurança

A prevenção de ataques cibernéticos envolve a utilização de sistemas seguros, implementação de controles e mudanças no comportamento dos usuários.

O curso apresenta cinco categorias de boas práticas.

### 4.1. Conscientização de pessoas

A segurança também depende das atitudes dos usuários.

Algumas práticas importantes:

- Adotar uma abordagem de segurança centrada nas pessoas.
- Reduzir comportamentos negligentes dos funcionários.
- Orientar os usuários sobre técnicas comuns de phishing.
- Incentivar hábitos seguros no ambiente digital.

### 4.2. Controle de acesso a ativos críticos

Consiste em proteger o acesso a dispositivos, sistemas e informações importantes.

Boas práticas:

- Proteger o acesso de dispositivos remotos.
- Armazenar e utilizar senhas com segurança.
- Aplicar o princípio do menor privilégio.

**Princípio do menor privilégio**

Cada usuário deve receber somente as permissões necessárias para executar suas atividades.

Isso reduz os riscos de acessos indevidos e limita os possíveis danos causados por contas comprometidas.

### 4.3. Proteção de dados confidenciais

As informações sensíveis precisam receber cuidados especiais.

Boas práticas:

- Dar atenção especial aos usuários privilegiados.
- Monitorar o acesso de terceiros aos dados.
- Manter cópias de segurança (backups) das informações confidenciais.

### 4.4. Segurança robusta e proteção de rede

A infraestrutura de uma organização precisa contar com mecanismos de proteção e acompanhamento.

Boas práticas:

- Utilizar políticas de segurança cibernética.
- Proteger a rede corporativa.
- Realizar auditorias regulares de segurança.

### 4.5. Gerenciamento de identidades

O gerenciamento de identidades busca garantir que os usuários sejam identificados e autenticados corretamente.

Boas práticas:

- Utilizar mecanismos de segurança biométrica.
- Implementar autenticação multifator (MFA).

**Autenticação multifator (MFA)**

É um mecanismo que exige mais de uma forma de verificação para confirmar a identidade de um usuário.

Isso adiciona uma camada extra de proteção às contas e aos sistemas.

### Importância das boas práticas

A aplicação dessas medidas pode reduzir significativamente os riscos de incidentes cibernéticos.

Os ataques podem causar grandes prejuízos financeiros e danos à reputação de uma organização. Por isso, a prevenção é uma parte essencial da estratégia de segurança.

---

## 5. Red Team vs. Blue Team

Com o aumento da quantidade e da complexidade das ameaças cibernéticas, as organizações passaram a adotar estratégias mais estruturadas de proteção.

Nesse contexto, surgem equipes especializadas em simular ataques e fortalecer as defesas dos sistemas.

### Red Team

O Red Team é formado por profissionais que realizam simulações de ataques cibernéticos.

Seu objetivo é identificar vulnerabilidades e avaliar a capacidade de proteção de redes, sistemas e aplicações.

Esses profissionais utilizam conhecimentos sobre ameaças e técnicas de ataque para testar a segurança de uma organização, sempre dentro do escopo autorizado.

### Blue Team

O Blue Team é responsável pela defesa dos sistemas e infraestruturas.

Seu papel é identificar ameaças, responder a incidentes e desenvolver estratégias para fortalecer os mecanismos de proteção.

Entre suas atividades estão:

- Monitoramento de redes e sistemas.
- Identificação de atividades suspeitas.
- Resposta a incidentes de segurança.
- Fortalecimento dos mecanismos de defesa.
- Correção de falhas identificadas.

### Purple Team

O Purple Team representa a integração entre as atividades do Red Team e do Blue Team.

Em vez de trabalharem de maneira isolada, as equipes compartilham conhecimentos e colaboram para melhorar a segurança da organização.

**Vantagens:**

- Melhor comunicação entre as equipes.
- Compartilhamento de conhecimentos.
- Identificação e correção de vulnerabilidades.
- Melhoria dos mecanismos de defesa.
- Otimização do tempo e dos processos.

### Comparação entre as equipes

| Equipe | Principal objetivo |
|---|---|
| Red Team | Simular ataques e identificar vulnerabilidades. |
| Blue Team | Defender sistemas e responder a ameaças. |
| Purple Team | Integrar ataque e defesa para melhorar a segurança. |

### Certificações apresentadas

O material também apresenta duas certificações relacionadas à área:

- Certified Ethical Hacker (CEH).
- EC-Council Certified Security Analyst (ECSA).

Essas certificações estão relacionadas ao conhecimento em segurança cibernética e análise de segurança.

---

## 6. Conceitos importantes

| Termo | Significado |
|---|---|
| Cibersegurança | Proteção de sistemas, redes, dispositivos e informações contra ameaças digitais. |
| Hacking | Exploração de sistemas e tecnologias utilizando conhecimentos técnicos. |
| Cracker | Pessoa que compromete sistemas de maneira maliciosa. |
| Black Hat | Hacker que atua com objetivos maliciosos. |
| White Hat | Hacker ético que atua com autorização. |
| Grey Hat | Hacker que pode identificar falhas sem autorização prévia. |
| Phishing | Técnica de fraude baseada em enganar usuários. |
| DNS Spoofing | Manipulação ou falsificação de informações relacionadas ao DNS. |
| XSS | Vulnerabilidade que permite executar scripts no navegador de usuários. |
| SQL Injection | Vulnerabilidade que permite manipular consultas SQL. |
| DoS | Ataque de negação de serviço. |
| DDoS | Ataque distribuído de negação de serviço. |
| MFA | Autenticação que utiliza múltiplos fatores de verificação. |
| Red Team | Equipe que simula ataques autorizados. |
| Blue Team | Equipe responsável pela defesa. |
| Purple Team | Integração entre as atividades de ataque e defesa. |

---

## 7. Conclusão

A cibersegurança é uma área essencial para proteger informações, sistemas, redes e dispositivos contra ameaças digitais.

Durante o curso, foram apresentados conceitos fundamentais sobre segurança, hacking, tipos de ameaças, boas práticas de prevenção e a atuação de equipes especializadas.

Também foi possível compreender que a segurança não depende apenas de ferramentas tecnológicas. A conscientização dos usuários, o gerenciamento de acessos e a colaboração entre profissionais são fundamentais para proteger uma organização.

O estudo desses conceitos representa um primeiro passo para aprofundar os conhecimentos na área de cibersegurança.

---

## 8. Referências e materiais de apoio

- Curso: **Princípios da Cibersegurança** — Cassiano Peres (DIO).
- Material de apoio: apresentação disponibilizada pelo professor.
- European Union Agency for Cybersecurity (ENISA): https://www.enisa.europa.eu/
- DIO: https://www.dio.me/
