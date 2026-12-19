# 🛡️ Security Notes & Write-ups

Repositório de estudo em **segurança ofensiva / pentest**, com anotações próprias de metodologia e write-ups práticos de máquinas e laboratórios. O objetivo é documentar meu aprendizado de forma estruturada e demonstrar o raciocínio aplicado em cada desafio.

> [!note] Ética
> Todos os write-ups foram feitos em **ambientes autorizados** (TryHackMe, HackTheBox e CTFs). Flags, senhas e credenciais são **redigidas** — o foco é a metodologia e o raciocínio, não as respostas. Nenhum conteúdo de máquina ativa é publicado.

> [!important] Conteúdo pago
> **Write-ups completos apenas de rooms gratuitos.** Conteúdo de assinatura aparece aqui somente como **nota conceitual própria** — a técnica explicada com minhas palavras, sem o caminho de solução específico daquela máquina.
>
> A distinção é intencional: num room pago, o produto vendido é justamente o caminho de ataque, então redigir a flag não bastaria. Nada neste repositório reproduz enunciado de tarefa, texto de lição ou material das plataformas — apenas anotações autorais sobre conceitos de domínio público.

---

## 📝 Write-ups

| Máquina / Room | Plataforma | Dificuldade | Tags | Write-up |
|---|---|---|---|---|
| RootMe | TryHackMe | Easy | `#web` `#file-upload` `#suid` `#privesc` | [ver](<Write-ups/tryhackme/rootme.md>) |

> Novos write-ups são adicionados conforme concluo cada máquina. Use o [template](Write-ups/writeup-template.md) como base.

---

## 📚 Notas de estudo

Anotações próprias, organizadas por trilha e tópico.

### Pentester Júnior

| Nota | Tópicos |
|---|---|
| [Introdução ao Pentest](<Pentester Júnior/Fundamentos de Pentest/Introdução ao Pentest.md>) | Fundamentos, vulnerabilidade/ameaça/risco, mindset, ética |
| [Pentest Guiado - Web](<Pentester Júnior/Fundamentos de Pentest/Pentest Guiado - Web.md>) | IDOR, recuperação de senha fraca, upload, RCE |
| [Pentest Guiado - Infraestrutura](<Pentester Júnior/Fundamentos de Pentest/Pentest Guiado - Infraestrutura.md>) | Enumeração passiva/ativa, análise de vulnerabilidades |
| [Frameworks de Pentest](<Pentester Júnior/Fundamentos de Pentest/Frameworks de Pentest.md>) | OSSTMM, OWASP WSTG, NIST 800-115, PTES, ISSAF |
| [Reconhecimento Passivo](<Pentester Júnior/Reconhecimento de Rede/Reconhecimento Passivo.md>) | DNS, whois, crt.sh, redes sociais, Shodan/Censys |
| [Reconhecimento Ativo](<Pentester Júnior/Reconhecimento de Rede/Reconhecimento Ativo.md>) | ICMP, ARP, Nmap, tipos de scan, banner grabbing |
| [Forca Bruta em senhas](<Pentester Júnior/Ataques a Senhas/Forca Bruta em senhas.md>) | ICMP, ARP, Nmap, tipos de scan, banner grabbing |
| [Malwares de captura de dados](<Pentester Júnior/Malware/Malwares de captura de dados.md>) | ICMP, ARP, Nmap, tipos de scan, banner grabbing |

---

## 🗂️ Estrutura do repositório

```
├── README.md                     # este índice
├── .githooks/pre-commit          # barreira contra flags/credenciais
├── Write-ups/
│   ├── writeup-template.md        # modelo reutilizável
│   └── <plataforma>/<maquina>.md
└── Pentester Júnior/              # notas de estudo por trilha
```

Após clonar, ative a verificação de segredos — ela não vem ligada por padrão:

```bash
git config core.hooksPath .githooks
```

---

## 🧰 Ferramentas & tópicos recorrentes

`nmap` · `rustscan` · `gobuster` · `ffuf` · `Burp Suite` · `curl` · `Metasploit` · `searchsploit`
Enumeração · Broken Access Control (IDOR) · File Upload · RCE · Privilege Escalation
