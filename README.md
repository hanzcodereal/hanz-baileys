# Hanz Baileys

Library WebSocket WhatsApp untuk Node.js (multi-device).

## Instalasi

```bash
npm install hanz-baileys
```

Butuh Node.js 20 atau lebih baru.

## Contoh Penggunaan

```js
import makeWASocket, { useMultiFileAuthState } from "hanz-baileys";

const start = async () => {
  const { state, saveCreds } = await useMultiFileAuthState("session");

  const sock = makeWASocket({ auth: state });

  sock.ev.on("creds.update", saveCreds);

  sock.ev.on("connection.update", ({ connection }) => {
    if (connection === "open") console.log("Terhubung");
    if (connection === "close") start();
  });

  sock.ev.on("messages.upsert", async ({ messages }) => {
    const msg = messages[0];
    if (!msg.message || msg.key.fromMe) return;
    await sock.sendMessage(msg.key.remoteJid, { text: "Halo dari Hanz Baileys" });
  });
};

start();
```

## Login dengan Pairing Code

```js
if (!sock.authState.creds.registered) {
  const code = await sock.requestPairingCode("628xxxxxxxxxx");
  console.log("Pairing code:", code);
}
```

Kode pairing default adalah `HANZBAIL`. Kamu bisa mengisi kode sendiri sebanyak 8 karakter lewat parameter kedua `requestPairingCode`.

## Struktur

```
lib/       kode utama (Socket, Utils, Store, Signal, WABinary, dll)
WAProto/   definisi protobuf WhatsApp
```
