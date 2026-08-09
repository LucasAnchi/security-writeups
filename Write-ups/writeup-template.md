# <Nome da Máquina/Room> — <Plataforma>

> [!info] Metadados
> **Plataforma:** TryHackMe · **Dificuldade:** <Easy/Medium/Hard> · **Status:** <retired/gratuita> · **Data:** <AAAA-MM-DD>
> **Tags:** #web #linux #privesc
> **Autorizado:** Laboratório oficial da plataforma — teste conduzido em ambiente autorizado.

> [!warning] Sem spoilers sensíveis
> Flags, senhas e credenciais foram **redigidas** (`FLAG{REDACTED}`, `<senha-redigida>`). O foco deste write-up é o **raciocínio e a metodologia**, não as respostas.

---

## Resumo

<2–3 frases descrevendo, em alto nível, o que era a máquina e o caminho de ataque completo.>

> Exemplo: A enumeração revelou uma função de upload sem validação de tipo, o que permitiu subir um webshell e obter RCE como `www-data`. A partir daí, uma configuração incorreta no `sudo` possibilitou a escalação de privilégios até `root`.

**Caminho de ataque (resumido):**
`Enumeração` → `<vulnerabilidade inicial>` → `Foothold (<usuário>)` → `<vetor de privesc>` → `root`

---

## 1. Enumeração

> Objetivo: entender a superfície do alvo antes de atacar. Ver [Enumeração](<../Pentester Júnior/Fundamentos de Pentest/Pentest Guiado - Infraestrutura.md#enumeração>).

```bash
export TARGET=10.10.10.10
nmap -sC -sV -oN nmap/initial.txt $TARGET
```

**O que chamou atenção e por quê:**
- Porta/serviço X → <por que é interessante>.
- Porta/serviço Y → <hipótese que isso levantou>.

<Cole apenas a saída relevante, não o dump inteiro.>

---

## 2. Foothold (Acesso inicial)

> A vulnerabilidade explorada, como você a identificou e a prova de acesso.

**Hipótese:** <o que você suspeitou e por quê>

**Exploração:**
```bash
<comando/payload — com credenciais e flags redigidas>
```

**Raciocínio:** <por que esse passo, o que a resposta te disse, qual foi o próximo movimento>

**Prova de acesso:**
```
$ whoami
www-data
```

> [!note] Beco sem saída (opcional, mas valioso)
> Tentei `<abordagem X>`, mas não funcionou por causa de `<motivo Y>`. Isso me direcionou para `<abordagem Z>`.

---

## 3. Escalação de Privilégios

> O vetor de privesc e o raciocínio até o root/administrador.

**Enumeração pós-acesso:**
```bash
<linpeas / sudo -l / getcap / cron / etc.>
```

**Vetor identificado:** <descrição>

**Exploração:**
```bash
<comando/payload>
```

**Prova de root:**
```
$ id
uid=0(root) gid=0(root) groups=0(root)
```

---

## 4. Mitigação

> Como o defensor teria evitado cada etapa da cadeia. Esta seção é o que diferencia um write-up profissional de um simples walkthrough.

- **<vulnerabilidade do foothold>:** <recomendação prática>. (Ref: **CWE-XXX** · **OWASP <categoria>**)
- **<vetor de privesc>:** <recomendação prática>.
- **Defesa em profundidade:** <controle que teria contido o impacto mesmo após o comprometimento inicial>.

---

## 5. Lições aprendidas

- <1–3 bullets: o que você tirou disso — técnica nova, padrão a reconhecer no futuro, erro que evitaria>.

---

## Referências

- <link para a room/máquina>
- <CVE, cheat sheet, artigo ou ferramenta relevante consultada>
