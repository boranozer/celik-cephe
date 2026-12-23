# Emeği Geçenler / Ses Kaynakları

Oyundaki gerçek ses kayıtları aşağıdaki ücretsiz lisanslı kaynaklardan alınıp kırpıldı, normalize edildi ve işlendi (`public/sounds/`).

| Oyundaki dosyalar | Kaynak | Lisans |
|---|---|---|
| `rifle_*.mp3`, `cannon_*.mp3` (perdesi düşürülmüş tüfek kaydı) | "gunshot sounds", Vincent Sevedge (Tabasco), [OpenGameArt](https://opengameart.org/content/gunshot-sounds) | OpenGameArt sayfasında CC0; paketin içindeki dosya CC-BY 3.0 diyor, bu yüzden güvenli tarafta kalıp atıf veriyoruz: © 2009 Vincent Sevedge, CC BY 3.0 |
| `explosion_*.mp3`, `explosion_big_*.mp3` | Kenney, "Sci-fi Sounds" ([kenney.nl](https://kenney.nl/assets/sci-fi-sounds)), "150 Combat Sound Effects" derlemesi üzerinden ([OpenGameArt](https://opengameart.org/node/195932)) | CC0 1.0 |
| `rumble_*.mp3` | bretbernhoft, "Rumbling Sound Effects" ([OpenGameArt](https://opengameart.org/content/rumbling-sound-effects)) | CC0 1.0 |
| `engine_0.mp3` | pauliuw, "Engine sounds" ([OpenGameArt](https://opengameart.org/node/4438)) | CC0 1.0 |

Son Hücum, Demir Yürüyüş’ün iki kaydıyla yeni GarageBand düzenlemesini birleştirir. Demir Yürüyüş, Çelik Cephe için bestelenen 144 BPM özgün enstrümantal parçadır. MIDI düzenlemesi ve çevrimdışı miks araçları proje klasöründedir. Fırtına Hattı ve Çelik Nabız (112 BPM) da Çelik Cephe için bestelenen özgün parçalardır; GarageBand ile gelen orkestra örnekleriyle seslendirilip ffmpeg ile miksleştirilmiştir (`tools/storm-score.mjs`, `tools/iron-score.mjs`). Dinamik müzik ve diğer sentezlenmiş sesler oyunun kendi ses motorunda gerçek zamanlı üretilir (`src/game/audio.js`, `src/game/music.js`).
3D modeller ve dokular Blender ve Three.js ile bu proje için üretilmiştir.

Hava aracı döngüleri (rotor, jet, pervane), siren, füze, kuyu, araştırma ve enerji sesleri de aynı ses motorunda sentezlenir; ek dosya kullanılmaz.

Sesli anonslar (`public/sounds/voice/`) Google AI Studio'da Gemini 3.8 Flash TTS ile üretildi: Türkiye Jett (ana klasör), Rusya Arlo (`ru/`), ABD Kira (`us/`), Çin Cruz (`cn/`); aksanlar üslup tarifiyle verildi. Birlik cevapları (`birlik/`) ve görev telsizi (`gorev/`) aynı araçla, birliklerde ülke başına üçer ayrı sesle üretildi. Kırpma ve telsiz efekti bu projede uygulandı. Yayın öncesinde bu çıktının ticari kullanım koşulları Google AI Studio şartlarından doğrulanmalı.
