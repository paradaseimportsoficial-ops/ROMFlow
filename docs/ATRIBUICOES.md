# Créditos

O protocolo nativo de consulta e autenticação foi adaptado de Moto Firmware Downloader (MFD), de JoshRob.

- Origem: https://github.com/JoshRob297/moto-firmware-downloader
- Revisão de referência: b5ea93a (v1.3.4).
- Código-fonte consultado: mfd-cli.mjs e docs/AUTHENTICATION.md.
- Licença MIT integral: [THIRD_PARTY_LICENSES.txt](../THIRD_PARTY_LICENSES.txt), também exibida no aplicativo.

O aplicativo não é um produto oficial da Motorola ou Lenovo.

## Pesquisa de versão Samsung

A consulta pública de versão por modelo/CSC em `SamsungVersionLookup.java` foi adaptada do fluxo `VersionFetch.kt` do Bifrost 2.1.4, de Zachary Wander. Contribuição para o método de download sem IMEI: henr1kas, creditado no README original. Não foram incorporados o motor FUS, o arquivo `auth_param.dat`, bibliotecas de download, geração de identificadores, descriptografia ou interface do Bifrost.

- Origem: https://github.com/zacharee/Bifrost/tree/2.1.4
- Arquivos de referência: `common/src/commonMain/kotlin/tk/zwander/common/tools/VersionFetch.kt`, `Request.kt`, `FusClient.kt`, `IFusClient.kt`.
- Licença MIT integral e aviso original: [LICENSE-BIFROST.txt](LICENSE-BIFROST.txt), exibidos em Sobre.
- A consulta de versão não estabelece tamanho, disponibilidade para download ou compatibilidade de instalação. O ROMFlow não é um produto oficial da Samsung.

## Publicidade

Google Mobile Ads SDK 25.5.0 e User Messaging Platform 4.0.0 são dependências distribuídas pelo Maven Google, sujeitas aos termos e licenças de seus fornecedores.
Documentação e termos: https://developers.google.com/admob/android/quick-start e https://developers.google.com/terms
Privacidade Google: https://policies.google.com/privacy

## Motor Samsung Odin

A biblioteca Samsung Odin deriva de Samloader-RS/Odin, de John Wu (topjohnwu), sob Apache License 2.0. O ROMFlow incorporou ponte JNI e adaptações privadas ao fluxo de consulta, preparação e instalação. O texto integral da licença está em [LICENSE-SAMLOADER-ODIN.txt](LICENSE-SAMLOADER-ODIN.txt) e é acessível em Sobre. Os avisos de copyright nos arquivos adaptados são preservados. 

- Origem: https://github.com/topjohnwu/samloader-rs
- Licença: https://github.com/topjohnwu/samloader-rs/blob/main/LICENSE


## Ícones de apoio

Os ícones Pix, PayPal e GitHub são do Font Awesome Free 6.7.2, de Fonticons, Inc. (2024), com conversão para Android VectorDrawable e adaptação de cores. Consulte o [aviso dos ícones](LICENSE-SUPPORT-ICONS.txt), a [página do Font Awesome](https://fontawesome.com/license/free) e o [texto integral da licença CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode.en).
