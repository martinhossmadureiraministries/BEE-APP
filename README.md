# Bíblia de Estudo Epignósis

Aplicação de estudo bíblico com o texto integral em português, títulos e subsecções
nativas, referências cruzadas, mapas interativos, interlinear com Strong e morfologia,
planos de leitura e oração — e modo offline completo.

> Este repositório contém **apenas os binários** das aplicações. O código-fonte é privado.

---

## Descarregar

| Plataforma | Ficheiro | Link |
|---|---|---|
| **Android** (7.0+) | `biblia-epignosis.apk` | [⬇ Descarregar APK](../../releases/download/android/biblia-epignosis.apk) |
| **Windows** (10/11, 64 bits) | `biblia-epignosis-setup.exe` | [⬇ Descarregar instalador](../../releases/download/windows/biblia-epignosis-setup.exe) |

Links diretos, permanentes e sem login: apontam sempre para a **compilação mais recente**
de cada plataforma. Versões e somas de verificação: [página de releases](../../releases).

> **iPhone / iPad:** a versão iOS está temporariamente indisponível para distribuição
> pública (requisitos da Apple para assinatura e TestFlight). A app continua a funcionar
> no Safari/Chrome do iPhone como aplicação web progressiva, através do botão
> *Adicionar ao ecrã principal*.

---

## Como instalar

### 🤖 Android

1. Descarregue o `biblia-epignosis.apk`.
2. Quando o sistema pedir, autorize **instalar de fontes desconhecidas** para o navegador
   ou gestor de ficheiros usado.
3. Abra o ficheiro e confirme **Instalar**.
4. Se já tiver uma versão anterior, instale **por cima** — a biblioteca offline, marcações
   e preferências são mantidas.

Requer Android 7.0 ou superior. O APK é assinado com a chave oficial do projeto; se o
Android recusar a atualização, é sinal de que instalou antes uma cópia de outra origem
(desinstale essa e instale esta).

### 🪟 Windows

1. Descarregue o `biblia-epignosis-setup.exe`.
2. O **SmartScreen** pode mostrar «O Windows protegeu o seu PC» — a aplicação não tem
   certificado comercial de assinatura. Clique em **Mais informações → Executar mesmo assim**.
3. Escolha a pasta de instalação. O instalador cria atalhos no Ambiente de Trabalho e no
   Menu Iniciar.

Funciona 100% offline depois da instalação. Requer Windows 10/11 de 64 bits.

## Verificar a integridade

Cada ficheiro tem um `.sha256` correspondente no mesmo release (no iOS, um único
`checksums.txt` cobre todos os ficheiros).
No Windows (PowerShell):

```powershell
Get-FileHash .\biblia-epignosis-setup.exe -Algorithm SHA256
```

No macOS/Linux:

```bash
shasum -a 256 biblia-epignosis.apk
```

O valor obtido deve coincidir com o do ficheiro `.sha256`. Se não coincidir, apague o
ficheiro e descarregue novamente.

---

## Versões

As três aplicações partilham o mesmo código-fonte e o mesmo número de versão base.
O sufixo numérico (ex.: `1.10.0.130`) é o *build number* sequencial.

- **Android** → [release `android`](../../releases/tag/android)
- **Windows** → [release `windows`](../../releases/tag/windows)

---

## Perguntas frequentes

**Preciso de internet para usar?**
Só para criar conta, sincronizar entre dispositivos e descarregar módulos adicionais.
A Bíblia, os mapas, o interlinear e os planos incluídos funcionam offline.

**É gratuita? Sim.** Não há compras dentro da aplicação.

**Encontrei um erro. Onde reporto?**
Abra uma *issue* neste repositório com a plataforma, a versão (visível em
*Configurações → Sobre*) e uma descrição do problema. Para falhas de segurança, siga a
política de divulgação responsável do projeto em vez de abrir uma issue pública.

**E no iPhone?**
Por agora, use a versão web: abra o site no Safari e escolha *Partilhar → Adicionar ao ecrã
principal*. Fica com ícone e funcionamento offline, sem App Store. A app nativa para iOS
volta quando o processo de assinatura/TestFlight estiver concluído.

**Porque é que o Windows avisa que o ficheiro é desconhecido?**
Porque o instalador não tem um certificado de assinatura de código comercial (que tem um
custo anual). Pode confirmar a integridade pelo SHA-256 acima.

---

## Quem desenvolveu

| | |
|---|---|
| **Desenvolvedor** | Martinho S. S. Madureira |
| **Ministério responsável** | Ministério Martinho S. S. Madureira (*Martinho S. S. Madureira Ministries*) |
| **País** | Angola |
| **Email** | martinhossmadureiraministries@gmail.com |
| **WhatsApp** | [+244 927 791 547](https://wa.me/244927791547) |
| **Site / app web** | <https://epignosis-scripture-companion.lovable.app> |

**Martinho S. S. Madureira** é estudioso da Bíblia, líder de jovens e produtor de
conteúdos teológicos em Angola. Casado com Ilda Madureira, dedica a vida a criar pontes
entre a sã doutrina e as novas ferramentas digitais.

A **Bíblia de Estudo Epignósis** foi idealizada, escrita e desenvolvida por ele, e é
assinada pelo **Ministério Martinho S. S. Madureira**, que assegura o desenvolvimento, a
publicação das atualizações e a distribuição gratuita da aplicação. O propósito é
simples: colocar uma Bíblia de estudo completa — texto integral, comentários,
referências cruzadas, dicionários, mapas, interlinear e planos de leitura — nas mãos de
qualquer crente, **sem custo e a funcionar sem internet**.

Toda a aplicação (Android, Windows e versão web) é distribuída **gratuitamente**. Não há
compras dentro da aplicação. Quem quiser semear neste trabalho pode fazê-lo pela área
**Doações** dentro da app.

Encontrou um problema, tem uma sugestão ou quer contar como a app o ajudou? Escreva para
o email ou pelo WhatsApp acima — a mensagem chega directamente ao desenvolvedor.

---

© Ministério Martinho S. S. Madureira. Distribuição gratuita
