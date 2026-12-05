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
| **iPhone / iPad** (iOS 15+) | `.ipa` | [⬇ Ver ficheiros do release iOS](../../releases/tag/ios) |

Links diretos, permanentes e sem login: apontam sempre para a **compilação mais recente**
de cada plataforma (Android e Windows). No iOS, o ficheiro disponível depende da assinatura
— ver a secção abaixo. Versões e somas de verificação: [página de releases](../../releases).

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

### 🍎 iPhone / iPad

O iOS não permite instalar aplicações fora da App Store com a mesma facilidade do Android,
e **exige sempre assinatura**. Consulte o [release `ios`](../../releases/tag/ios) para ver qual
o ficheiro disponível:

- **`biblia-epignosis.ipa` (assinado)** — instala apenas em dispositivos registados no perfil
  de provisionamento (distribuição *ad-hoc*). Use Finder/AirDrop ou uma ferramenta de sideload.
- **`biblia-epignosis-unsigned.ipa`** — **não** instala tal e qual. Tem de ser re-assinado com
  o seu Apple ID, por exemplo com **Sideloadly** ou **AltStore**.
- **Recomendado:** TestFlight ou App Store, a partir da compilação `app-store-connect`.

Requer iOS 15.0 ou superior.

---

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
- **iOS** → [release `ios`](../../releases/tag/ios)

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

**Porque é que o Windows avisa que o ficheiro é desconhecido?**
Porque o instalador não tem um certificado de assinatura de código comercial (que tem um
custo anual). Pode confirmar a integridade pelo SHA-256 acima.

---

© Ministérios Martinho S. Madureira. Distribuição gratuita.
