# 🌤️ WeatherApp — Previsão do Tempo (Android · Java · MVC)

Aplicativo Android **nativo em Java** que consome a API pública **Open-Meteo** para
exibir as condições atuais do tempo (temperatura aparente, umidade, pressão e
descrição do céu) de qualquer coordenada, além de descobrir o **nome da cidade**
por geocodificação reversa (API BigDataCloud).

O projeto foi construído com fins **didáticos**, seguindo rigorosamente o padrão
de arquitetura **MVC (Model-View-Controller)** e com **comentários explicativos
em todos os arquivos**.

> Este projeto é a versão Android da aplicação PHP de referência (que usava as
> mesmas APIs). A lógica de negócio — mapa de códigos WMO, geocodificação reversa
> e consumo da Open-Meteo — foi espelhada em Java.

---

## 📐 Arquitetura MVC

O padrão MVC separa a aplicação em três camadas com responsabilidades bem definidas:

- **Model** — os dados e o acesso a eles (rede, regras de dados).
- **View** — a interface com o usuário (tela).
- **Controller** — o intermediário que orquestra Model ↔ View.

### Fluxo de dados (diagrama)

```
 ┌──────────────────────────┐
 │           VIEW           │   MainActivity.java
 │  (Interface / Tela)      │   - Botões, campos, ProgressBar
 │                          │   - Só exibe e captura toques
 └────────────┬─────────────┘
              │  1) usuário toca em "Buscar" / "Usar minha localização"
              │     loadWeather(lat, lon, view)
              ▼
 ┌──────────────────────────┐
 │        CONTROLLER        │   WeatherController.java
 │  (Regra de negócio)      │   - Recebe o pedido da View
 │                          │   - Aciona o Model
 └────────────┬─────────────┘
              │  2) fetchWeather(lat, lon, callback)
              ▼
 ┌──────────────────────────┐
 │           MODEL          │   WeatherRepository.java  + WeatherData.java
 │  (Dados / Rede)          │   - Chama Open-Meteo (clima)
 │                          │   - Chama BigDataCloud (cidade)
 └────────────┬─────────────┘
              │  3) devolve WeatherData (ou erro) pelo callback
              ▼
 ┌──────────────────────────┐
 │        CONTROLLER        │   - Repassa o resultado
 └────────────┬─────────────┘
              │  4) view.showWeather(data) / view.showError(msg)
              ▼
 ┌──────────────────────────┐
 │           VIEW           │   - Atualiza a tela com os dados
 └──────────────────────────┘
```

---

## 🗂️ Estrutura de pastas

```
WeatherApp/
├── app/
│   ├── build.gradle                  # Dependências e config do módulo app
│   └── src/main/
│       ├── AndroidManifest.xml       # Permissões + Activity principal
│       ├── java/com/example/weatherapp/
│       │   ├── model/
│       │   │   ├── WeatherData.java        # POJO + mapa de códigos WMO
│       │   │   └── WeatherRepository.java  # Chamadas Retrofit (clima + cidade)
│       │   ├── controller/
│       │   │   └── WeatherController.java   # Intermediário Model ↔ View
│       │   └── view/
│       │       └── MainActivity.java        # Tela principal (View)
│       └── res/
│           ├── layout/activity_main.xml     # Layout Material Design
│           ├── values/strings.xml           # Textos em português
│           ├── values/colors.xml            # Paleta de cores (azul)
│           └── values/themes.xml            # Tema Material 3
├── build.gradle                      # Config raiz do projeto
├── settings.gradle                   # Módulos + repositórios
└── README.md                         # Este arquivo
```

---

## 🧩 Descrição das classes

| Classe | Camada | Responsabilidade |
|--------|--------|------------------|
| **WeatherData.java** | Model | POJO que guarda os dados do clima (temperatura aparente, umidade, código do tempo, pressão, cidade e descrição). Contém o mapa estático de códigos **WMO → descrição em português com emoji** e o método `getDescription(int code)`. |
| **WeatherRepository.java** | Model | Faz toda a comunicação de rede com **Retrofit 2 + Gson**. Contém as interfaces `OpenMeteoApi` e `GeocodingApi`, as classes de resposta (`WeatherResponse`, `GeocodingResponse`) e o método público `fetchWeather(lat, lon, callback)`. Também define a interface `WeatherCallback` (`onSuccess`/`onError`). |
| **WeatherController.java** | Controller | Intermediário entre Model e View. Expõe `loadWeather(lat, lon, view)` e a interface `WeatherView` (`showLoading`, `showWeather`, `showError`). Trata os callbacks do Repository. |
| **MainActivity.java** | View | Tela principal. Implementa `WeatherController.WeatherView`. Gerencia a geolocalização (`FusedLocationProviderClient`), a permissão em runtime (`ActivityResultLauncher`), a entrada manual de coordenadas e a exibição dos dados. |

---

## 📦 Dependências (app/build.gradle)

| Biblioteca | Versão | Para quê |
|-----------|--------|----------|
| `androidx.appcompat:appcompat` | 1.7.0 | Activity e temas compatíveis |
| `com.google.android.material:material` | 1.12.0 | Componentes Material Design 3 |
| `com.squareup.retrofit2:retrofit` | 2.9.0 | Chamadas HTTP declarativas |
| `com.squareup.retrofit2:converter-gson` | 2.9.0 | Conversão JSON ↔ objetos Java |
| `com.google.android.gms:play-services-location` | 21.2.0 | Geolocalização (GPS) |

**Configuração de SDK:** `compileSdk 34`, `minSdk 24` (Android 7.0), `targetSdk 34`.

---

## 🌐 APIs utilizadas

**1. Previsão do tempo — Open-Meteo**

```
https://api.open-meteo.com/v1/forecast
    ?latitude={lat}
    &longitude={lon}
    &current=apparent_temperature,relative_humidity_2m,weather_code,surface_pressure
    &timezone=America/Sao_Paulo
```

**2. Geocodificação reversa (nome da cidade) — BigDataCloud**

```
https://api.bigdatacloud.net/data/reverse-geocode-client
    ?latitude={lat}
    &longitude={lon}
    &localityLanguage=pt
```

Ambas são **gratuitas e não exigem chave de API**.

---

## ▶️ Como importar e rodar no Android Studio

1. Abra o **Android Studio** (versão Hedgehog/Iguana ou mais recente).
2. Menu **File → Open…** e selecione a pasta `WeatherApp/`.
3. Aguarde o **Gradle Sync** baixar as dependências (precisa de internet).
   - Se pedir para instalar o **Android SDK 34**, aceite.
4. Conecte um dispositivo físico (com **Depuração USB** ativada) **ou** crie um
   emulador (**Device Manager → Create Device**, API 24 ou superior).
5. Clique em **Run ▶ (Shift+F10)** para compilar e instalar o app.

### Usando o app
- **Entrada manual:** digite a latitude e a longitude e toque em **Buscar**.
  - Exemplo (Bebedouro/SP): latitude `-20.9057`, longitude `-48.4795`.
- **Localização automática:** toque em **📍 Usar minha localização** e conceda a
  permissão quando solicitado.

> ℹ️ Não há Gradle Wrapper (`gradlew`) versionado neste pacote. Ao abrir o
> projeto, o Android Studio gera/gerencia o wrapper automaticamente. Caso rode
> por linha de comando, execute primeiro `gradle wrapper` para gerá-lo.

---

## 🔐 Permissões necessárias

Declaradas no `AndroidManifest.xml`:

- `INTERNET` — para as chamadas às APIs.
- `ACCESS_FINE_LOCATION` e `ACCESS_COARSE_LOCATION` — para a geolocalização.

As permissões de localização são solicitadas **em tempo de execução** (runtime),
como exige o Android 6.0+. Se o usuário negar, o app continua funcionando com a
**entrada manual de coordenadas**.

---

## 🧑‍🏫 Observações didáticas

- Todo o código está **comentado em português**, explicando cada bloco e método.
- Métodos públicos usam comentários no estilo **Javadoc** (`@param`, `@return`).
- Os erros de rede são tratados e exibidos com **mensagens amigáveis** ao usuário.
- A separação MVC é estrita: a **View não faz rede**, o **Model não conhece a
  tela**, e o **Controller** costura as duas pontas.
