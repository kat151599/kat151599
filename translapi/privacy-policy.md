# Translapi — Privacy Policy

**Effective date / Дата вступления в силу: 22 November 2026 / 22 ноября 2026 года**  
**Last updated / Последнее обновление: 22 November 2026 / 22 ноября 2026 года**

[English](#english) · [Русский](#русский)

---

## English

### 1. What Translapi does

Translapi is a browser extension that translates text selected by the user on websites, including chat interfaces. It can display a translation in a popup or replace the selected text with a translation. It connects to an **OpenAI-compatible API endpoint configured by the user**. Users provide their own API URL, API key, and model.

**Important:** When you request a translation, the selected text is transmitted to the API provider you configured. It may contain personal or confidential information. Do not translate content you do not want that provider to receive.

### 2. Data handled by the extension

To provide its features, Translapi handles:

- **Selected text:** words, chat messages, or other webpage/form text that you select for translation.
- **Translation requests:** the selected text or text fragments, your configured target language, and your translation instructions (prompts).
- **API credentials:** the API endpoint URL, your API key, and model identifier.
- **Preferences:** chosen languages, prompts, timeout, keyboard shortcuts, and your consent setting.
- **Translation results:** responses received from your configured API provider, displayed in the page or used for replacement.

Because the extension runs on supported HTTP(S) webpages to detect user selections, it has broad page-access permissions. **Selecting text alone does not send that text to an API provider**. Sending selected content requires your saved consent and a translation action initiated by you.

### 3. Why data is used and when it is sent

Translapi uses these data only to provide and operate user-requested translation features.

- When you choose **Translate** or **Translate and Replace**, the extension sends the selected text (or an ordered array of text fragments), the target language, and applicable instructions to your chosen API endpoint. It sends the **API key as a Bearer authentication credential** to that endpoint.
- The **Test connection** button sends a fixed test instruction and test phrase, plus the API credentials required by your provider. **It does not send any selected webpage text.** This test is initiated separately and does not require consent to transmit selected text.
- The extension does not automatically submit entire pages, chats, or browsing histories for translation.

You must explicitly enable the in-extension consent setting before translating selected text. You can disable that setting at any time.

### 4. Recipients and third-party processing

**Your selected API provider is the third-party recipient** of translation requests and the authentication key. The provider is whichever endpoint you configure; examples may include OpenAI or a different OpenAI-compatible service.

The API provider may log, retain, use, or further process requests according to **its own privacy policy and terms**. Translapi's publisher does not control those practices. Review your provider's rules before sending sensitive material.

**Translapi has no developer-operated translation relay or user-account server.** As implemented, selected text, API keys, and translation results are **not sent to the publisher**. The publisher does not sell user data, use it for advertising, or run analytics or tracking code in the extension.

### 5. Local storage and retention

API credentials and preferences are stored locally in your browser profile using `chrome.storage.local`. That storage is restricted to trusted extension contexts. The extension does not intentionally maintain a persistent history of your selected texts or completed translations. The current selection and translation result are handled temporarily in memory while the feature is in use.

Local settings remain until you change or clear them or remove the extension. **Local browser storage is not a dedicated encrypted password vault**; anyone with sufficient access to your device or browser profile may be able to retrieve stored credentials.

Data received by the API provider may be retained independently under that provider's rules. Removing Translapi does not delete records already held by an API provider.

### 6. Security and browser permissions

Remote API endpoints must use **HTTPS**. Unencrypted HTTP is permitted only for explicit local development on `localhost` or `127.0.0.1`. API redirects are not followed. Connection to a configured provider requires browser permission for that provider's origin.

The extension uses page access to detect selected text and display its translation controls, `storage` to retain settings, and `contextMenus` to show translation actions. These features do not grant the publisher access to your stored credentials.

No software or local storage mechanism can guarantee absolute security. Keep your API key private and avoid translating sensitive material unless you trust the provider you selected.

### 7. Your controls

You can:

- Change or remove your API key and provider in Translapi settings.
- Disable consent for sending selected text, preventing further translation requests.
- Manage or revoke extension site/API access in your browser's extension settings.
- Uninstall the extension or clear its local data.

For deletion of requests already received by an API provider, contact that provider directly.

### 8. Changes to this policy

This policy may change as Translapi changes. The date above will be updated when material changes are made. If a future version introduces new recipients, data uses, or tracking, the policy and relevant in-extension disclosures must be updated before those practices begin.

### 9. Contact

For privacy questions or requests regarding **Translapi itself**, contact its publisher via [the public GitHub issue tracker](https://github.com/kat151599/kat151599/issues). **Do not post your API key, chat messages, or other private information in a public issue.** After publication, the Chrome Web Store listing may also provide a publisher contact method.

---

## Русский

### 1. Назначение Translapi

Translapi — расширение браузера для перевода выделенного пользователем текста на сайтах, включая переписки. Перевод можно показать в отдельном окне или вставить вместо выделенного текста. Расширение подключается к **совместимому с OpenAI API, который выбирает пользователь**. Адрес API, ключ и модель пользователь вводит самостоятельно.

**Важно:** при запуске перевода выделенный текст отправляется выбранному API-провайдеру. В тексте могут содержаться личные или конфиденциальные сведения. Не переводите информацию, которую не хотите передавать этому провайдеру.

### 2. Какие данные обрабатываются

Для выполнения своих функций Translapi использует:

- **Выделенный текст:** слова, сообщения из чатов, текст веб-страниц и полей ввода, который пользователь решил перевести.
- **Данные запроса:** выделенный текст или его фрагменты, язык перевода и настроенные пользователем инструкции (промпты).
- **Данные подключения:** URL API, ключ API и название модели.
- **Настройки:** языки, промпты, таймаут, горячие клавиши и отметку о согласии на отправку текста.
- **Результаты перевода:** ответы выбранного провайдера, которые отображаются пользователю или используются для замены текста.

Расширение работает на доступных HTTP(S)-страницах, чтобы обнаруживать выделение и показывать элементы управления. Поэтому ему нужен широкий доступ к страницам. **Само выделение текста не отправляет его API-провайдеру**: для отправки нужны сохранённое согласие и действие перевода со стороны пользователя.

### 3. Для чего используются данные и когда они передаются

Translapi обрабатывает данные только для предоставления функций перевода по запросу пользователя.

- При выборе **«Просто перевести»** или **«Перевести и заменить»** расширение отправляет выделенный текст (либо массив его фрагментов), язык результата и соответствующие инструкции на выбранный API. Для авторизации на этот адрес отправляется **API-ключ в заголовке Bearer**.
- Кнопка **«Проверить подключение»** отправляет заранее заданную тестовую фразу и необходимые данные подключения. **Выделенный текст со страницы при этом не передаётся.** Проверка запускается отдельно и не требует согласия на отправку выделенного текста.
- Расширение не отправляет целые страницы, переписки и историю браузера автоматически.

Перед первым переводом выделенного текста пользователь должен явно сохранить согласие на такую отправку. Впоследствии согласие можно отозвать в настройках.

### 4. Кому передаются данные

**Получатель запросов — API-провайдер, которого указал сам пользователь.** Это может быть OpenAI или другой совместимый сервис.

Такой провайдер может сохранять и обрабатывать запросы в соответствии **с собственной политикой конфиденциальности и условиями**. Издатель Translapi не управляет этими правилами. Перед передачей чувствительных данных ознакомьтесь с политикой выбранного провайдера.

**У Translapi нет сервера-посредника для перевода или сервера пользовательских учётных записей.** В текущей реализации выделенный текст, API-ключ и результат перевода **не отправляются издателю расширения**. Издатель не продаёт пользовательские данные, не использует их для рекламы и не применяет в расширении аналитику или трекеры.

### 5. Хранение данных

Настройки и API-ключ сохраняются локально в профиле браузера с помощью `chrome.storage.local`. Доступ к ним ограничен доверенными компонентами расширения. Translapi не создаёт постоянную историю выделенного текста или выполненных переводов. Текущее выделение и результат обрабатываются временно в памяти во время работы функции.

Локальные настройки хранятся, пока пользователь не изменит или не удалит их либо не удалит расширение. **Локальное хранилище браузера не является специальным зашифрованным сейфом для паролей**: человек с достаточным доступом к устройству или профилю браузера потенциально может извлечь сохранённый ключ.

Отправленные API-провайдеру данные могут храниться у него по собственным правилам. Удаление Translapi не удаляет данные, уже полученные провайдером.

### 6. Безопасность и разрешения

Подключение к удалённым API допускается только через **HTTPS**. Обычный HTTP разрешён исключительно для локальной разработки через `localhost` или `127.0.0.1`. Переадресации API не выполняются. Для подключения к выбранному API браузер запрашивает разрешение на соответствующий адрес.

Доступ к страницам нужен для работы с выделением текста, разрешение `storage` — для локальных настроек, а `contextMenus` — для пунктов контекстного меню. Эти разрешения не означают, что издатель получает доступ к вашим данным подключения.

Абсолютную безопасность программного обеспечения и локального хранилища гарантировать нельзя. Берегите API-ключ и не отправляйте конфиденциальные сведения провайдеру, которому не доверяете.

### 7. Управление данными

Пользователь может:

- Изменить или удалить API-ключ и адрес провайдера в настройках Translapi.
- Отключить согласие на передачу выделенного текста, запретив новые запросы перевода.
- Изменить или отозвать разрешения расширения в настройках браузера.
- Удалить расширение или очистить его локальные данные.

Для удаления запросов, уже полученных API-провайдером, необходимо обращаться непосредственно к нему.

### 8. Изменения политики

При изменении Translapi эта политика может обновляться. Дата в начале документа будет изменена при существенных правках. Если в будущей версии появятся новые получатели данных, новые цели обработки или отслеживание, политика и соответствующие предупреждения в расширении должны быть обновлены до начала такой обработки.

### 9. Контакты

По вопросам конфиденциальности, связанным **с самим Translapi**, можно обратиться к издателю через [публичные GitHub Issues](https://github.com/kat151599/kat151599/issues). **Не публикуйте API-ключи, личные сообщения и другую закрытую информацию в открытых обсуждениях.** После публикации расширения дополнительные контакты могут появиться на его странице в Chrome Web Store.
