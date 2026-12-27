<!-- Header Visual -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F1C1C,50:2D2926,100:FF751F&height=170&section=header&text=Leonardo%20de%20Oliveira%20Oi&fontSize=38&fontColor=FFFFFF&fontAlignY=35&desc=Pentester%20%26%20OffSec%20Specialist%20%7C%20Threat%20Hunter%20%26%20IR%20%7C%20Professor%20%40%20FIAP%20%7C%20Founder%20%40%20OiSecurity&descAlignY=58&descSize=14" width="100%" alt="Header" />
</div>

<!-- Typing Subtitle -->
<div align="center">
  <a href="https://oisecurity.co">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1000&color=FF751F&center=true&vCenter=true&width=760&lines=Pentester+%26+Especialista+em+Seguran%C3%A7a+Ofensiva+(Red+Team+%2F+AD);Threat+Hunting+%26+Incident+Response+em+Grandes+Comprometimentos;AI-First+%26+Security-First+para+Processos+e+Neg%C3%B3cio;Detection+Engineering+(YARA-L+%7C+KQL)+%26+Automations" alt="Typing SVG" />
  </a>
</div>

<br/>

<!-- Perfil + Foto em /assets -->
<table>
  <tr>
    <td width="28%" align="center" valign="middle">
      <img src="assets/profile.jpg" width="210" style="border-radius: 16px; border: 2px solid #FF751F;" alt="Leonardo de Oliveira Oi" />
      <br/><br/>
      <a href="https://linkedin.com/in/leonardooliveoi"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
      <a href="https://oisecurity.co"><img src="https://img.shields.io/badge/OiSecurity-FF751F?style=for-the-badge&logo=shield&logoColor=white" alt="OiSecurity"/></a>
      <a href="mailto:SEU_EMAIL"><img src="https://img.shields.io/badge/Email-1F1C1C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
    </td>
    <td width="72%" valign="top">
      <h3>Sobre</h3>
      <p>
        Sou <strong>Pentester e Especialista em Segurança Ofensiva</strong>, atuando na interseção entre
        <strong>ataque real, Threat Hunting, resposta a incidentes e governança de risco</strong> — sempre com visão de
        <strong>processos e negócio Security-First</strong>. Não trabalho para entregar PDF de 300 páginas cheio de ruído de scanner:
        meu foco é embutir segurança na operação e traduzir vulnerabilidades técnicas em <strong>exposição real de negócio</strong>,
        do código ao Active Directory, da detecção no SIEM à decisão executiva.
      </p>
      <ul>
        <li><strong>Corporativo:</strong> Senior Security Analyst na <strong>Stefanini Cyber</strong> — atuação como Threat Hunter e Incident Responder em grandes comprometimentos, Threat Intelligence, engenharia de detecção (<code>Google SecOps / YARA-L</code>, <code>Microsoft Sentinel / Defender XDR / KQL</code>) e integração com <code>MISP</code>.</li>
        <li><strong>Academia:</strong> Professor presencial na <strong>FIAP</strong> (Unidade Paulista) — Segurança Ofensiva, Pentest, Active Directory, Hacker Mindset e labs práticos de SOC / Purple Team.</li>
        <li><strong>Empreendedorismo:</strong> Fundador e Consultor Principal da <strong>OiSecurity</strong> e <strong>OiAcademy</strong> — pentests white-box/black-box, validações <code>PCI-DSS v4.0</code>, hardening Fortinet, SOC/NOC gerenciado e mentorias.</li>
      </ul>
    </td>
  </tr>
</table>

---

## ⚡ AI-First: Como eu uso IA e Automação para bater de frente com hackers

> Atacantes já usam automação e IA para escalar reconhecimento, phishing e exploração. Defender ou testar segurança no braço, em velocidade manual, é perder antes de começar.

Meu fluxo de trabalho é **AI-First por padrão** — não para "substituir" análise técnica, mas para **eliminar trabalho braçal, acelerar triagem e aumentar profundidade ofensiva e defensiva**:

| Frente | Como aplico no dia a dia | Stack / Ferramentas |
| :--- | :--- | :--- |
| **Agentes & CLI Coding** | Uso **Claude Code** e agentes de código integrados ao terminal/VS Code para acelerar criação de scripts de recon, parsers de logs, refatoração de payloads, revisão de código (white-box) e automação de relatórios técnicos. | `Claude Code` · `VS Code Continue` · `Open Interpreter` · `Strix AI` |
| **LLMs Locais & Cloud** | Modelos locais via Ollama para análise privada de evidências e logs sensíveis (sem vazar dado de cliente), combinados com modelos de nuvem para raciocínio complexo e validação de hipóteses de ataque. | `Ollama (Qwen 2.5 Coder / Llama / DeepSeek-R1)` · `OpenRouter` · `Gemini API` |
| **Automação Defensiva (SOC/CTI)** | Pipelines self-hosted em **n8n** para ingestão de feeds de ameaças (como CERT.br), enriquecimento de IoCs, correlação de alertas e triagem assistida por LLM antes de escalar para o analista. | `n8n (Self-hosted)` · `Wazuh` · `MISP` · `Docker` · `Cloudflared` |
| **Detection Engineering Assistida** | Aceleração na prototipagem, revisão de lógica e tuning de regras de detecção (YARA-L e KQL) cruzando TTPs do MITRE ATT&CK com comportamentos reais de Active Directory e cloud. | `Google SecOps (YARA-L)` · `Sentinel / Defender XDR (KQL)` |

---

## 🎯 Projetos & Iniciativas em Destaque

| Projeto / Iniciativa | Domínio | Impacto |
| :--- | :--- | :--- |
| **[Shodan-RedTeam-Search](https://github.com/leooliveoi/Shodan-RedTeam-Search)** | `Recon` · `Python` | Utilitário open-source para acelerar descoberta e triagem de superfície de ataque externa em operações de Red Team e pentest. |
| **The Master Cat Europe (Lab AD/Web)** | `Purple Team` · `FIAP` | Lab corporativo multi-tier completo (Nginx/PHP-FPM, jump host Alpine, workstation Windows 11, DC com AD/AD CS, 15 flags e ITSM em Python) para avaliações práticas. |
| **OiSecurity — Managed SOC & Pipelines** | `Blue Team` · `n8n` | Arquitetura enxuta de monitoramento e resposta unindo Wazuh, automações em n8n e triagem por LLM para reduzir gargalos operacionais. |
| **AGP — Arquitetura e Gestão de Pentests** | `Educação` · `OiAcademy` | Formação ao vivo (32h) focada em transformar execução técnica em metodologia estruturada e entregáveis de valor executivo. |

---

## 🏆 Histórico & Impacto Selecionado

* **Segurança Ofensiva & 30+ Pentests Internacionais:** Condução de testes de invasão (web, API, infra, AD e segmentação **PCI-DSS v4.0**) em ambientes de alta conformidade, atuando diretamente com clientes e QSAs nos EUA.
* **Threat Hunting & Incident Response:** Atuação direta em grandes comprometimentos — da identificação de movimentação lateral e persistência até contenção, análise de causa raiz e fortalecimento de processos Security-First para evitar reincidência.
* **Visão de Processos & Negócio (Security-First):** Estruturação de fluxos de segurança integrados ao ciclo de vida da operação, reduzindo atrito entre times técnicos e liderança enquanto diminui tempo de remediação e risco real.
* **Responsible Disclosure:** Identificação e reporte responsável de exposição massiva de PII em portal logístico de empresa Fortune 500.
* **Resposta & Infraestrutura Crítica:** Investigações forenses em firewalls **Fortinet FortiGate 100F**, upgrades de cluster HA e hardening de VPN/Geo-IP.
* **Liderança:** Experiências prévias como Tech Lead SOC & Principal Pentester (Infoprotect), PCI-DSS Security Consultant & Senior Pentester (Intersec Worldwide), Security Advisor (US ProTech / Anamo) e Lead Pentester (Cybernetik).

---

## 🛠️ Stack Técnica

<div align="left">
  <p><strong>Ofensiva & Red Team</strong></p>
  <img src="https://img.shields.io/badge/Burp_Suite_Pro-FF751F?style=flat-square&logo=portswigger&logoColor=white" />
  <img src="https://img.shields.io/badge/Nmap-1F1C1C?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Impacket-1F1C1C?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/NetExec-1F1C1C?style=flat-square&logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/BloodHound_%2F_Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" />
  <img src="https://img.shields.io/badge/Certipy_%2F_BloodyAD-1F1C1C?style=flat-square&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Nuclei_%2F_ffuf-1F1C1C?style=flat-square&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Hashcat_%2F_Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" />

  <p><strong>Defensiva, SIEM & Forense</strong></p>
  <img src="https://img.shields.io/badge/Google_SecOps_(YARA--L)-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Microsoft_Sentinel_(KQL)-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Wazuh-00A9E0?style=flat-square&logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/MISP-1F1C1C?style=flat-square&logo=shield&logoColor=white" />
  <img src="https://img.shields.io/badge/FortiGate_%2F_FortiOS-EE3124?style=flat-square&logo=fortinet&logoColor=white" />
  <img src="https://img.shields.io/badge/Timesketch_%2F_Plaso-1F1C1C?style=flat-square&logo=python&logoColor=white" />

  <p><strong>AI-First, Automação & Infra</strong></p>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/Ollama_(Local_LLM)-1F1C1C?style=flat-square&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux_(Kali_%2F_Ubuntu_%2F_Alpine)-FCC624?style=flat-square&logo=linux&logoColor=black" />
</div>

---

## 🎓 Formação & Certificações

* **Executive MBA em Cibersegurança e Governança** — FIAP *(2026–2027, bolsa integral por mérito)*
* **MBA em Gestão da Inovação e Empreendedorismo** — Faculdade Descomplica *(2026)*
* **MBA em Segurança da Informação** — *(2024)*
* **Bacharelado em Análise e Desenvolvimento de Sistemas** — Universidade Anhembi Morumbi *(2022)*

`SYCP` · `CPPS` · `CAPC` · `CC (ISC2)` · `eJPT` · `CRTA` · `CPIA`

---

## 📊 GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=SEU_USUARIO&show_icons=true&bg_color=1F1C1C&title_color=FF751F&text_color=FFFFFF&icon_color=FF751F&border_color=332E2E&hide_border=false" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SEU_USUARIO&layout=compact&bg_color=1F1C1C&title_color=FF751F&text_color=FFFFFF&border_color=332E2E&hide_border=false" alt="Top Languages" />
</div>

<!-- Footer Visual -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F1C1C,50:2D2926,100:FF751F&height=95&section=footer" width="100%" alt="Footer" />
</div>
