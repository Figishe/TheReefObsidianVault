Есть Eleven Labs в сэйбере подписочный, но Корука говорит бедный все равно.
Есть Qwen TTS бесплатный и локально разворачиваемый.

QWEN TTS умеет:
- generate_custom_voice: predefined speakers + instruction + phrase = voice
- generate_voice_clone: reference voice audio + phrase = voice
- voice design: instruction + phrase = voice

Если подобрать голос из оригинальной озвучки готики, то можно набрать сэмплов на разное настроение \ интонацию героя и генерировать всё через clone, вместо instruct будет audio.

Нужно разделение голосов по эмоциям и интонации (вопрос, утверждение). По идее можно сразу при написании диалогов размечать таблично:


| q_scared | Ты уверен?     |
| -------- | -------------- |
| neutral  | Не беспокойся. |

#❓ Но видимо не прямо в obsidian, формат таблиц странный. Или норм?
#❓ Удобно ли будет работать чисто в google sheets?