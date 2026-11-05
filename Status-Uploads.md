# Status Uploads

How a status or config reaches the web dashboard, and what to do when it does not.

## What happens when you connect

When you connect to an ELOC and start recording, the app saves the device's status (and config, and
a map position when there is a GPS fix) as files in its own private queue on the phone. It then
tries to upload them to Firebase straight away.

After you start or stop a mode, the page keeps showing **Setting mode…** or **Stopping…** until the
app has read the device's configuration, normally a few seconds. **Wait for it before leaving the
page:** leaving disconnects from the device, and the upload would then have no configuration. If the
device does not answer, the app asks up to twice more and then carries on. On a device that keeps not
answering, that can take up to about a minute.

Connecting to a device that is already recording or detecting saves the **status only**, on purpose,
and connecting to a stopped device saves nothing. So blank config columns on the web dashboard are
normal for those rows.

You will see a **Status Upload** notification while that is happening:

| Notification says | Meaning |
|---|---|
| Checking ELOC status to upload | The attempt has started. |
| Uploading ELOC status… | Talking to Firebase now. |
| ELOC information was successfully uploaded | Done — it is in the dashboard. |
| Upload will be retried when there is a connection | Nothing was lost. See below. |

## If the phone has no connection

Nothing is lost. The files stay in the queue on the phone and the upload is retried automatically in
the background — you do **not** have to open the app again. The retry happens as soon as the phone
has a network, and it survives the app being closed, the phone running out of memory, and a reboot.

How often a failed attempt is retried follows **Status upload interval** in the app preferences
(15 min / 30 min / 1 hr / 2 hrs).

You can stop a pending upload with **Cancel** on the notification. That drops the scheduled retry;
the next connection to a device will queue a fresh one.

## Forcing an upload

Menu → **Upload ELOC status** runs an attempt immediately. If one is already in flight the app says
"An upload is already in progress" — wait for it to finish.

## Checking it arrived

Web dashboard → **Status Uploads**. Each row shows **Capture Time** (when the app read the device)
and **Upload Time** (when it reached Firebase). A gap between the two is normal and simply means the
phone had no connection in between.

## Troubleshooting

- **Rows stop appearing for one ranger.** Check that phone has a working internet connection, then
  open the app once and watch the notification.
- **Everything stops uploading for everyone.** Check the lockout protocol version — see the
  **_Upload-Status-(Lockout)** page. A version mismatch makes the app refuse to upload and ask for an
  app update instead.
- **A capture is missing entirely.** A response that came back from the device with no content is
  never queued (it could never be uploaded). Reconnect and read the status again.

> Waiting for the configuration and asking again apply to app **5.47** and later. Before that, the
> page returned as soon as the status arrived, and a configuration the device failed to send was lost.
>
> The rest applies to app **5.46** and later. Before that, an upload was retried only for as long as the app
> process happened to stay alive — and in 5.45 a status saved without a matching config response was
> not scheduled at all — so an upload could sit on the phone until the app was next opened.
