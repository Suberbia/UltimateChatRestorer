# Telegram Chat Converter

Import a Telegram chat backup back into Telegram.

If you exported a chat from Telegram and want those messages in Telegram again, this converter is for you. For example, you may have changed accounts, deleted a chat but kept the export, or want to move an old group's history into a new group.

Telegram cannot import its own JSON or HTML exports directly. The converter turns your export into the WhatsApp chat format, which Telegram's import feature accepts. It does not restore the original chat: the messages are added to the chat you choose and marked as imported. It runs in your web browser. There is nothing to install, and your messages are not uploaded anywhere by the converter.

**Status:** early version. Try it with a small chat before relying on it.

## What you need

- A computer with Chrome, Edge or Firefox
- Telegram Desktop, to export your chat
- Telegram on your phone, to import it
- The file `telegram-chat-converter.html` from this page

## Step 1: Download the converter

1. Click `telegram-chat-converter.html` in the file list at the top of this page.
2. Click the download button (an arrow pointing down, near the top right of the file).
3. Find the file in your Downloads folder.

## Step 2: Export your chat

1. Open Telegram Desktop on your computer and open the chat.
2. Click the three dots in the top right corner, then **Export chat history**.
3. Tick photos, videos, voice messages and files, and raise the size limit if needed.
4. Choose **JSON** as the format (recommended). HTML also works.
5. Click **Export** and wait for it to finish.

## Step 3: Convert it

1. Double-click `telegram-chat-converter.html`. It opens in your browser.
2. Choose the format you exported, JSON or HTML.
3. Choose the folder that Telegram created. Your browser may call this "uploading", but the files stay on your computer.
4. Tick your chats and choose the phone you will import on (Android or iPhone).
5. Click **Convert chats**, then **Save** for each chat. You will get a ZIP file.

## Step 4: Import it on your phone

Copy the ZIP file to your phone.

- **Android:** unzip it, select the text file together with all the other files, tap **Share** and choose **Telegram**.
- **iPhone:** open the **Files** app, press and hold the ZIP file, tap **Share** and choose **Telegram**.

Then choose where the messages should go: a contact who has also saved your number, or a group where you are an admin.

## What to expect

- Imported messages are marked as imported.
- Replies appear as quoted text.
- Reactions and text styling (such as bold) are not kept.
- Join notices and pinned message notices are left out.

## Problems and solutions

| Problem | What to try |
|---|---|
| "No result.json found" | You probably exported as HTML. Choose HTML in the converter. |
| "No messages.html found" | You probably exported as JSON. Choose JSON in the converter. |
| The chat is too large or the page freezes | Untick **Include videos**, or export a shorter date range. |
| Some files show as "Media omitted" | Export again with that media type ticked and a higher size limit. |
| Text arrives but photos do not | This is a [reported issue with Telegram's import](https://dev.to/s_t_ae6f13c69a431fda2ee4b/telegrams-whatsapp-import-drops-your-photos-why-it-happens-and-how-to-fix-it-3c3o). The converter cannot control this step. |
| Dates look wrong | Delete the imported messages if Telegram allows it, and report the problem here. |

## Privacy

Your exported chats contain private messages, including other people's. Keep them somewhere safe, and delete the export and ZIP files when you no longer need them. Never attach them to a bug report.

## Reporting a problem

Open the **Issues** tab and describe what you did, what you expected and what happened. Include your phone type, your browser and the export format. Do not include real messages or names.
