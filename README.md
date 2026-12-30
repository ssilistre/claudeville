# Claudeville

Watch a Turkish-speaking town go about its day. Walk into Çınarlı, tell one resident a piece of news, then follow the conversations and diaries to see who heard it and who believed it.

[Try the scripted town](#try-the-scripted-town) · [Run with a model](#run-with-a-model) · [Türkçe](#türkçe)

| In the eight-person town | What to watch |
| --- | --- |
| ![Hasan, the baker](environment/frontend_server/static_dirs/assets/characters/profile/Sam_Moore.png) **Hasan Yılmaz** | At Has Fırın, Hasan wants to teach his apprentice Yusuf the trade. His first goal counts their conversations. |
| ![Nermin, the pharmacist](environment/frontend_server/static_dirs/assets/characters/profile/Maria_Lopez.png) **Nermin Şahin** | At Ak Eczane, Nermin wants to put money aside for customers who need help paying for medicine. |
| ![Fatma, the restaurant owner](environment/frontend_server/static_dirs/assets/characters/profile/Jane_Moreno.png) **Fatma Arslan** | At Gül Lokanta, Fatma is saving to publish a cookbook of her mother's recipes. |

The [town file](reverie/towns/cinarli.json) defines the cast, jobs, shifts and goals. The interface and conversations are in Turkish.

## Try the scripted town

You'll need Docker with the Compose plugin and Make. From the repository root, build the image and start the [scripted model](reverie/dev_fake_llm.py). It runs inside the container and needs no model credentials.

```bash
docker compose build
make sahte SAHTE_NAME=claudeville-demo
```

1. Open [the local simulator](http://127.0.0.1:8790/simulator_home) in a fresh browser profile. Under **Ayarlar** (settings), check that the model is `fake/model` and leave voice and live integrations off. The browser can remember previous settings.
2. Pick **8 kişi** under **Sakinler** and press **Başlat** (start). Select a resident on the map or in the bottom strip. **Durum** shows their activity, needs and current goal.
3. Use **Hız** to change the playback speed or **Sonraki eyleme geç** to skip to the next action. Around noon the script sends residents to the tea house when they can go. Watch for conversation bubbles.
4. Open [the camera tour](http://127.0.0.1:8790/simulator_home?tur=1) to cycle through residents and pan across the map. Press `V` for video mode.

The script exercises the interface with prepared responses. Use a language model to explore how residents interpret new information. To finish, press **Durdur** in settings, then run `docker stop claudeville-demo`.

> **Keep the simulator on localhost.** It has no sign-in. The web controls can spend money, change a town and access saved conversations. Docker mounts the checkout, so even a scripted run writes local state. Avoid sharing run folders or entering private information.

## Give two people the same news

In **Ziyaretçi → Olay**, choose **Yalnız seçtiklerim görsün**. Select Hasan and Nermin, enter the following sentence and press **Göster**.

> Arasta'da yarın bir kitap pazarı kurulacak.

Only those two see the notice about tomorrow's book market. Check the feed for the witnesses. Ask Fatma what she has heard, then look at **Günlük** after bedtime. She may never hear about the market. If a witness tells her, the memory has a source and a degree of belief. A sleepy witness sees a queued notice on waking.

Repeat with **Herkese duyur** and no location to compare a town-wide announcement. The [experiment tests](reverie/backend_server/tests/test_deney.py) show exactly what enters each resident's memory.

| On the map | What you can do |
| --- | --- |
| **Yaşam** | Follow someone, inspect **İlişkiler** (relationships) or read their diary. **Konuş → Telefon** sends a message from an unknown number. A resident at work may read it later. |
| **Ziyaretçi** | Choose **Kasabaya gir**, click a destination or walk with the arrow keys. Get close enough for **Konuş** to show **Yanında**. **Duymaz** means the resident cannot hear you. |
| **Sipariş** and **Para ver** | Start with a simulated 1,000 TL. Order food, a snack, a drink or goods at venue prices, or give a resident whole lira from their card. |
| **İnşa** | Place an object or obstacle, move a resident and try **Geri al** to undo an edit. |

<details>
<summary>Town rules, memory and the end of the day</summary>

- **Messages and events.** A spoken line can contain 200 characters and a resident can have two waiting. A private notice takes 3–200 characters and up to six named witnesses or everyone currently at a place. Public events can have a start time, a place and a kind such as danger, celebration or bad news. Up to two can be open. With a location, people there witness it and others hear about it later. **Olay iptal** cancels an event.
- **Work and money.** Residents earn wages by attending shifts. At a staffed counter the owner receives the price of a purchase. The owner and staff on shift eat free. Daily income and rent also move balances. The school closes on public holidays. Shops depend on the owner's shift and presence.
- **Needs and feelings.** Hunger, fatigue and bladder pressure can interrupt plans. [limbic](https://github.com/fistu4088/limbic) tracks feelings, mood, affection, trust and resentment. A missed shift, rain or a broken promise can change a relationship. A grudge can fade with time and friendly contact.
- **Hearsay.** Recall depends on recency, importance and who is present. [Belief](reverie/backend_server/persona/belief.py) depends on trust and independent sources. A second-hand report carries less weight. Repeating a claim as a visitor can raise belief only up to 0.9. A name that doubles as an ordinary word can be misidentified.
- **Health.** [The simulation](reverie/backend_server/persona/health.py) draws mild illnesses from the date, resident, season and exposure. Someone may stay home and recover over several days. Saying someone is ill changes what listeners believe, while the simulation controls the person's health.
- **Goals.** [Progress](reverie/backend_server/persona/goals.py) comes from balances, conversations or off-shift time at a place. After seven days without progress a resident reconsiders. After fourteen they give up and can move on to their next goal. A smaller cast omits goals involving absent people.
- **Night.** Residents dream, weigh up to three uncertain claims and write a [Turkish diary entry](reverie/backend_server/persona/diary.py). After three failed attempts the simulation stores a fallback line. The next day they remember yesterday's entry. The clock can skip ahead when everyone is asleep. The diary is also available through `/api/diary/?name=<resident>&limit=<n>`, newest first. An unknown name returns 404.
- **Persistence.** The town saves every simulated hour, at the date change and on stop. A restart can resume the latest save, including visitor money and events. An open conversation ends. **Yeni kasaba** starts a separate town and keeps the previous folder.

</details>

## Run with a model

Choose a provider before starting. [Compose](docker-compose.yml) reads an optional local `.env` file. Keep its values private. A new checkout defaults to Claude through the Claude Agent SDK (`claude-agent-sdk`).

| Provider | Setup | Cost boundary |
| --- | --- | --- |
| Claude | Set `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` or supply `ANTHROPIC_API_KEY`. Choose `haiku`, `sonnet` or `opus` in settings. | **Başlat** enables model calls. Check the spending limit before starting. |
| Local OpenAI-compatible server | Set `CLAUDEVILLE_LLM_PROVIDER=openai` and enter a reachable server address and installed model name. The server must support structured JSON replies. | Runs on your hardware. The Claude budget does not meter these requests. |
| Remote OpenAI-compatible server | Add a profile under **Modeller** and assign it to residents. | The selected provider receives prompts and may charge for calls independently. |

```bash
docker compose build
docker compose run --rm --service-ports claudeville
```

Open [the simulator on port 8000](http://127.0.0.1:8000/simulator_home). Check **Ayarlar** before **Başlat**. Çınarlı has 6, 8 or 16 residents. The original Smallville sets have 3 or 10. Use **Yeni kasaba** to start fresh after the scripted demo.

Compose sets `CLAUDEVILLE_MODEL=sonnet` and `CLAUDEVILLE_BUDGET_USD=1`. For a Claude start, **Harcama limiti ($)** overrides the starting amount. The default maximum accepted by the panel is $20 (`CLAUDEVILLE_BUDGET_MAX_USD`). Use **Güncelle** to adjust the limit, **Durdur** to stop the run and **Duraklat** to pause playback.

> **Mixed providers can exceed the displayed limit.** **Harcanan** adds Claude spending to estimated DeepSeek costs. The [budget checks](reverie/backend_server/persona/prompt_template/claude_structure.py) compare the two amounts separately against the limit. The [estimator](reverie/backend_server/persona/prompt_template/llm_openai.py) needs a recognized model and reported cache usage. Unpriced requests and ElevenLabs voice charges fall outside this measure. Check each provider's own usage controls.

<details>
<summary>Local setup with MLX-Serve on Apple Silicon</summary>

Install MLX-Serve on the host and download a model it can serve. `make yerel` starts or checks the host server on port 11234. Compose uses `http://host.docker.internal:11234/v1` to reach it from the container.

Example settings for a machine with the Qwen model installed are below. The [Compose file](docker-compose.yml) also lists the default Gemma model.

```dotenv
CLAUDEVILLE_LLM_PROVIDER=openai
CLAUDEVILLE_LLM_BASE_URL=http://host.docker.internal:11234/v1
CLAUDEVILLE_LLM_MODEL=mlx-community/Qwen3.5-9B-4bit
CLAUDEVILLE_LLM_CTX=16384
CLAUDEVILLE_LLM_CONCURRENCY=4
```

`make llm-olc` makes five real requests to the configured server. The [probe](reverie/llm_olc.py) requires at least four valid JSON replies. Check the model name and context size if startup fails. The OpenAI-compatible path sends the resident's instructions and relevant memories with each request.

The clock waits for a delayed decision after `CLAUDEVILLE_THINK_LAG_STEPS` (default 12). The map may slow down and show **model bekleniyor**. Five consecutive qualifying failures pause the run. Rate limits and overload responses (429 and 529) do not count. The local backend probes for recovery. On Claude, fix the connection or credentials and press **Başlat** again.

</details>

<details>
<summary>Mix models, enable voices or connect a stream</summary>

**Models.** Under **Modeller**, add a named profile with a provider and model. **Sakin modelleri** assigns a profile to each resident. `genel` uses the shared configuration. The **OpenCode şablonu** preset fills the OpenCode endpoint (`https://opencode.ai/inference/openai/v1`). Stop before switching providers. The browser stores choices, and `/api/status/` reports active profiles.

For a remote profile, enter the environment variable **name** in `key_env`, for example `OPENCODE_API_KEY`. It must end in `_API_KEY`, `_KEY` or `_TOKEN`. The server checks the local key store under **Tüm ayarlar → Anahtarlar** before the container environment. The key store is a file on disk. Prefer environment variables on a shared machine. Keep voice and streaming credentials separate.

**Voices.** Sound starts off. Enabling it sends speech and thoughts to ElevenLabs, billed separately. Supply `ELEVENLABS_API_KEY` and select voices at [`/ayarlar`](http://127.0.0.1:8000/ayarlar). Zoom to at least 1.5× and center a resident to listen. The [voice service](reverie/backend_server/voice.py) caches audio per run. Defaults are `eleven_flash_v2_5` (`ELEVENLABS_MODEL`) and 20,000 characters per run (`CLAUDEVILLE_VOICE_BUDGET_CHARS`). A spoken line is limited to 300 characters and a thought to 200. When the allowance runs out the town continues in text.

**Streams.** **Canlı yayın** contains optional YouTube, Twitch, Kick and TikTok settings. The [event bridge](reverie/backend_server/bagis.py) maps supported events and chat votes to town actions. Keep these integrations off for a local demo. The camera tour works independently.

</details>

## Replay and development

- **Replay.** `make replay` needs an existing recording under `environment/frontend_server/storage/runs/`. Set `REPLAY_RUN` to its directory name and `REPLAY_START` to an available movement step. The [Makefile](Makefile) defaults to step 1170 and loops on [port 8765](http://127.0.0.1:8765/simulator_home). Stop the container named in the command output with `docker stop`. Replay reads recorded movement without calling Claude.
- **CLI.** `CLAUDEVILLE_SERVE=0 docker compose run --rm --service-ports claudeville` opens the terminal menu. `run N` advances N steps using the configured provider. This bypasses the web start button and can incur charges.
- **Checks.** `make olc` checks Python syntax and lints changed Python files. `make test` runs the unit tests. `make qa` checks syntax, runs Ruff and executes the suite in Docker.

<details>
<summary>Evaluate a real model after changing the prompts or hardware</summary>

Start with six residents and check for stuck characters or tracebacks. For a longer trial choose a new 16-person town with concurrency four. Run through a full simulated day and night, speak to one resident, give another money, place an order, stop and restart.

The project's evaluation targets are at most 20 wall-clock minutes per daytime hour, at most 10% unusable replies and no timeouts. Look for a Turkish reply within three steps, both transactions in the feed, one diary per resident and the saved step and time after restart. Treat these as acceptance criteria for your own run.

Inspect `llm_calls.jsonl` in the run directory for timing, profile, errors and token counts. [`python reverie/robotik_olc.py <run_dir>`](reverie/robotik_olc.py) counts repeated lines, echoes and assistant-like phrasing. The scripted demo cannot establish model quality.

</details>

## Türkçe

Claudeville'de Çınarlı sakinlerini işte ve evde takip edebilir, biriyle konuşabilir veya bir haberin kasabada nasıl yayıldığını gözlemleyebilirsin. Her sakinin ihtiyaçları, ilişkileri, cüzdanı ve uzun vadeli hedefleri var. Örneğin fırıncı Hasan'ın ilk hedefi çırağı Yusuf'a işi öğretmek. İlerlemeyi Yusuf'la yaptığı konuşmaların sayısı belirliyor.

### Model anahtarı olmadan başla

Docker Compose ve Make ile depo kökünde aşağıdaki komutları çalıştır.

```bash
docker compose build
make sahte SAHTE_NAME=claudeville-demo
```

[Kasabayı aç](http://127.0.0.1:8790/simulator_home). Temiz bir tarayıcı profilinde, **Ayarlar** menüsünde `fake/model` seçili olsun. Ses ve yayın bağlantılarını kapalı tut. **Sakinler** listesinden varsayılan sekiz kişilik Çınarlı'yı seçip **Başlat**'a bas. Hazır yanıtlarla çalışan bu sürümde öğle saatlerinde kıraathaneyi izle.

- **Yaşam** bölümünde bir sakine tıkla. **Durum**, **İlişkiler** ve **Günlük** sekmelerini incele. [Kamera turu](http://127.0.0.1:8790/simulator_home?tur=1) sırayla herkesin yanına gider. `V` ile video moduna geçebilirsin.
- **Ziyaretçi → Kasabaya gir** ile haritada yürü. Yakındayken konuşabilir, uzaktayken **Telefon** ile mesaj atabilirsin. Her yeni koşuda cüzdanında 1.000 sanal TL olur. Sipariş verebilir veya bir sakine para verebilirsin.
- **Ziyaretçi → Olay → Yalnız seçtiklerim görsün** ile Hasan ve Nermin'e “Arasta'da yarın bir kitap pazarı kurulacak.” mesajını göster. Dil modeliyle çalışırken Fatma'ya haberi duyup duymadığını sor. Habere ne kadar inandığı, kimden duyduğuna bağlı. Gece günlük yazarken şüpheli haberleri yeniden değerlendirir.
- **İnşa** ile eşya veya engel koyabilir, bir sakini taşıyabilir ve son düzenlemeni geri alabilirsin.

**Duraklat** oynatmayı duraklatır. Koşuyu bitirmek için **Durdur**'a basıp `docker stop claudeville-demo` çalıştır. Kasaba her simülasyon saatinde, gün değişiminde ve durdurulduğunda kaydedilir. **Yeni kasaba** önceki kaydı korur.

### Gerçek model ve harcama

[Model kurulumunda](#run-with-a-model) anlatılan sağlayıcıyı seç. Claude için `CLAUDE_CODE_OAUTH_TOKEN` veya `ANTHROPIC_API_KEY` gerekir. Yerel bir sunucu için `CLAUDEVILLE_LLM_PROVIDER=openai` ayarla. Apple Silicon üzerinde MLX-Serve ile `make yerel` sunucuyu başlatır, `make llm-olc` beş gerçek istekle yanıt biçimini ölçer.

İmajı oluşturduktan sonra `docker compose run --rm --service-ports claudeville` komutuyla [asıl arayüzü aç](http://127.0.0.1:8000/simulator_home). Çınarlı için 6, 8 veya 16 kişiyi, eski Smallville için 3 veya 10 kişiyi seçebilirsin. Önce sağlayıcıyı, sakinlerin model profillerini ve harcama limitini kontrol et. **Başlat** ile ücretli çağrılar başlayabilir.

**Harcama limiti** varsayılan olarak 1 ABD dolarıdır. **Harcanan** alanı Claude harcaması ile hesaplanabilen DeepSeek maliyetini toplar. Uygulama bu iki tutarı sınırla ayrı ayrı karşılaştırır. Birden çok sağlayıcı kullandığında toplam harcama limiti aşabilir. Fiyatı hesaplanamayan çağrıları ve ElevenLabs ücretlerini ayrıca takip et.

Uygulamada oturum açma koruması yoktur. Yalnız kendi bilgisayarında kullan ve internete açma.

## Credits and license

Claudeville is a fork of [AlexHarn/claudeville](https://github.com/AlexHarn/claudeville), based on Stanford's [Generative Agents](https://github.com/joonspk-research/generative_agents) by Joon Sung Park and colleagues. Please cite the original paper if you use this project for research.

- **Code** is licensed under [Apache-2.0](LICENSE).
- **Tiles and characters** come from **Cute RPG World** by **PixyMoon**. The asset license requires crediting the author and pack.
- **Emotions and relationships** use [limbic](https://github.com/fistu4088/limbic) (MIT).
