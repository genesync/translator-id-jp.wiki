<html><body>
<!--StartFragment--><html><head></head><body><h2>🚀 Wiki: Translator‑ID‑JP</h2>
<h3>🎯 Overview</h3>
<p><strong>translator‑id‑jp</strong> adalah package modern buat yang pengen nerjemahin teks dari <strong>bahasa Indonesia ↔ Jepang</strong>. Sudah lengkap dengan <strong>romaji</strong>, <strong>level JLPT</strong>, dan bisa simpan histori terjemahan di Supabase. Oh iya, login-nya pake Google juga bisa. Semua udah dikemas, tinggal pakai aja kayak minum kopi sachet.</p>
<hr>
<h3>⚙️ Fitur Utama</h3>
<ul>
<li>
<p>🔄 Terjemahan dua arah: Indonesia ↔ Jepang</p>
</li>
<li>
<p>🔤 Romaji (pelafalan Latin) otomatis</p>
</li>
<li>
<p>🏷️ Info level JLPT (N5–N1)</p>
</li>
<li>
<p>💾 Simpan histori terjemahan ke Supabase per user</p>
</li>
<li>
<p>🔐 Login Google via Supabase Auth</p>
</li>
</ul>
<hr>
<h3>📦 Cara Instalasi</h3>
<pre><code class="language-bash">npm install @genesync/translator-id-jp
# atau
yarn add @genesync/translator-id-jp
</code></pre>
<hr>
<h3>🔌 Setup Supabase Step-by-Step (Jelas &amp; Beres)</h3>
<ol>
<li>
<p><strong>Bikin akun Supabase</strong> di <a href="https://supabase.com">supabase.com</a> lalu buat project baru.</p>
</li>
<li>
<p><strong>Buat tabel <code>translations</code></strong> di SQL Editor Supabase:</p>
</li>
</ol>
<pre><code class="language-sql">create table translations (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  input_text text not null,
  output_text text not null,
  romaji text,
  jlpt_level text,
  direction text check (direction in ('indonesia-japanese','japanese-indonesia')),
  created_at timestamp with time zone default now()
);
</code></pre>
<ol start="3">
<li>
<p><strong>Aktifkan Google OAuth</strong> di dashboard Supabase:</p>
</li>
</ol>
<ul>
<li>
<p>Masuk ke <code>Authentication → Providers → Google</code></p>
</li>
<li>
<p>Isi <code>Client ID</code> dan <code>Secret</code> (ambil dari Google Cloud Console)</p>
</li>
<li>
<p>Jangan lupa whitelist origin dan redirect URL (misalnya: <code>http://localhost:3000</code>)</p>
</li>
</ul>
<ol start="4">
<li>
<p><strong>Setup environment variables</strong> dengan <code>.env.local</code> (kalau pakai Next.js):</p>
</li>
</ol>
<pre><code class="language-env">NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
</code></pre>
<p>⚠️ Kalau kamu pakai Vite atau bundler lain, ubah prefix variabel sesuai kebutuhan. Misalnya:</p>
<pre><code class="language-env">VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
</code></pre>
<hr>
<h3>🔐 Masalah Umum &amp; Solusinya (Troubleshoot Guide)</h3>
<h4>❌ <code>process is not defined</code></h4>
<p><strong>Penyebab:</strong> kamu pakai project non-Node.js/Next.js dan <code>process.env</code> gak dikenali.</p>
<p><strong>Solusi:</strong> langsung ganti <code>process.env</code> dengan string dari <code>.env</code> saat runtime (atau pakai bundler env):</p>
<pre><code class="language-ts">const supabase = createClient(import.meta.env.VITE_SUPABASE_URL, import.meta.env.VITE_SUPABASE_ANON_KEY);
</code></pre>
<hr>
<h4>❌ <code>provider is not enabled</code></h4>
<p><strong>Penyebab:</strong> Google login belum diaktifkan di Supabase.</p>
<p><strong>Solusi:</strong> Aktifkan <code>Google Provider</code> di Supabase Auth &gt; Settings &gt; Providers.</p>
<hr>
<h4>❌ <code>relation "public.translations" does not exist</code></h4>
<p><strong>Penyebab:</strong> Tabel <code>translations</code> belum dibuat.</p>
<p><strong>Solusi:</strong> Pastikan SQL script-nya dijalankan dengan benar di SQL Editor.</p>
<hr>
<h4>❌ Gagal ambil avatar dari Google (<code>NS_BINDING_ABORTED</code>)</h4>
<p><strong>Penyebab:</strong> Masalah ini biasanya harmless. Browser nge-cancel fetch ke URL avatar dari Google.</p>
<p><strong>Solusi:</strong> Bisa diabaikan kalau tidak mengganggu fitur utama.</p>
<hr>
<h3>🛠️ Pakai di Project</h3>
<h4>Inisialisasi</h4>
<pre><code class="language-ts">import { Translator } from '@genesync/translator-id-jp';

const translator = new Translator({
  supabaseUrl: process.env.NEXT_PUBLIC_SUPABASE_URL!,
  supabaseKey: process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
});
</code></pre>
<h4>Login Google</h4>
<pre><code class="language-ts">await translator.signInWithGoogle();
// Setelah redirect balik: 
await translator.getCurrentUser();
</code></pre>
<h4>Terjemahkan</h4>
<pre><code class="language-ts">const result = await translator.translate({
  input_text: 'Selamat pagi',
  direction: 'indonesia-japanese'
});
console.log(result.output_text, result.romaji, result.jlpt_level);
</code></pre>
<h4>Lihat histori</h4>
<pre><code class="language-ts">const all = await translator.getTranslations();
</code></pre>
<h4>Logout</h4>
<pre><code class="language-ts">await translator.signOut();
</code></pre>
<hr>
<h3>🧩 React Example (Simple UI)</h3>
<pre><code class="language-tsx">import { useEffect, useState } from 'react';
import { Translator } from '@genesync/translator-id-jp';

const translator = new Translator({...});

function App() {
  const [user, setUser] = useState(null);
  const [translations, setTranslations] = useState([]);

  useEffect(() =&gt; {
    translator.getCurrentUser().then(setUser);
    translator.getTranslations().then(setTranslations);
  }, []);

  const doTranslate = async (text) =&gt; {
    const res = await translator.translate({ input_text: text, direction: 'indonesia-japanese' });
    setTranslations(prev =&gt; [res, ...prev]);
  };

  return (
    &lt;div&gt;
      {user ? &lt;button onClick={() =&gt; translator.signOut()}&gt;Logout&lt;/button&gt;
            : &lt;button onClick={() =&gt; translator.signInWithGoogle()}&gt;Login&lt;/button&gt;}
      {/* form input, display hasil */}
    &lt;/div&gt;
  );
}
</code></pre>
<hr>
<h3>📘 Ringkasan API</h3>

Fungsi | Keterangan
-- | --
signInWithGoogle() | Login via Google OAuth
getCurrentUser() | Ambil user saat ini
translate() | Proses terjemahan utama
getTranslations() | Ambil histori user
signOut() | Logout


<hr>
<h3>🧭 Langkah Selanjutnya</h3>
<ul>
<li>
<p>Tambahin fitur auto-translate saat ngetik</p>
</li>
<li>
<p>Tambahin pilihan bahasa Inggris ke Jepang</p>
</li>
<li>
<p>Support dark mode UI?</p>
</li>
<li>
<p>PR atau issue? Yuk open aja!</p>
</li>
</ul>
<hr>
<h3>🧾 Lisensi</h3>
<p>MIT. Dipakai boleh, dijual juga boleh — asal tetap manfaat buat umat 🙌</p></body></html><!--EndFragment-->
</body>
</html>## 🚀 Wiki: Translator‑ID‑JP

### 🎯 Overview

**translator‑id‑jp** adalah package modern buat yang pengen nerjemahin teks dari **bahasa Indonesia ↔ Jepang**. Sudah lengkap dengan **romaji**, **level JLPT**, dan bisa simpan histori terjemahan di Supabase. Oh iya, login-nya pake Google juga bisa. Semua udah dikemas, tinggal pakai aja kayak minum kopi sachet.

---

### ⚙️ Fitur Utama

* 🔄 Terjemahan dua arah: Indonesia ↔ Jepang
* 🔤 Romaji (pelafalan Latin) otomatis
* 🏷️ Info level JLPT (N5–N1)
* 💾 Simpan histori terjemahan ke Supabase per user
* 🔐 Login Google via Supabase Auth

---

### 📦 Cara Instalasi

```bash
npm install @genesync/translator-id-jp
# atau
yarn add @genesync/translator-id-jp
```

---

### 🔌 Setup Supabase Step-by-Step (Jelas & Beres)

1. **Bikin akun Supabase** di [[supabase.com](https://supabase.com/)](https://supabase.com) lalu buat project baru.
2. **Buat tabel `translations`** di SQL Editor Supabase:

```sql
create table translations (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  input_text text not null,
  output_text text not null,
  romaji text,
  jlpt_level text,
  direction text check (direction in ('indonesia-japanese','japanese-indonesia')),
  created_at timestamp with time zone default now()
);
```

3. **Aktifkan Google OAuth** di dashboard Supabase:

* Masuk ke `Authentication → Providers → Google`
* Isi `Client ID` dan `Secret` (ambil dari Google Cloud Console)
* Jangan lupa whitelist origin dan redirect URL (misalnya: `http://localhost:3000`)

4. **Setup environment variables** dengan `.env.local` (kalau pakai Next.js):

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

⚠️ Kalau kamu pakai Vite atau bundler lain, ubah prefix variabel sesuai kebutuhan. Misalnya:

```env
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
```

---

### 🔐 Masalah Umum & Solusinya (Troubleshoot Guide)

#### ❌ `process is not defined`

**Penyebab:** kamu pakai project non-Node.js/Next.js dan `process.env` gak dikenali.

**Solusi:** langsung ganti `process.env` dengan string dari `.env` saat runtime (atau pakai bundler env):

```ts
const supabase = createClient(import.meta.env.VITE_SUPABASE_URL, import.meta.env.VITE_SUPABASE_ANON_KEY);
```

---

#### ❌ `provider is not enabled`

**Penyebab:** Google login belum diaktifkan di Supabase.

**Solusi:** Aktifkan `Google Provider` di Supabase Auth > Settings > Providers.

---

#### ❌ `relation "public.translations" does not exist`

**Penyebab:** Tabel `translations` belum dibuat.

**Solusi:** Pastikan SQL script-nya dijalankan dengan benar di SQL Editor.

---

#### ❌ Gagal ambil avatar dari Google (`NS_BINDING_ABORTED`)

**Penyebab:** Masalah ini biasanya harmless. Browser nge-cancel fetch ke URL avatar dari Google.

**Solusi:** Bisa diabaikan kalau tidak mengganggu fitur utama.

---

### 🛠️ Pakai di Project

#### Inisialisasi

```ts
import { Translator } from '@genesync/translator-id-jp';

const translator = new Translator({
  supabaseUrl: process.env.NEXT_PUBLIC_SUPABASE_URL!,
  supabaseKey: process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
});
```

#### Login Google

```ts
await translator.signInWithGoogle();
// Setelah redirect balik: 
await translator.getCurrentUser();
```

#### Terjemahkan

```ts
const result = await translator.translate({
  input_text: 'Selamat pagi',
  direction: 'indonesia-japanese'
});
console.log(result.output_text, result.romaji, result.jlpt_level);
```

#### Lihat histori

```ts
const all = await translator.getTranslations();
```

#### Logout

```ts
await translator.signOut();
```

---

### 🧩 React Example (Simple UI)

```tsx
import { useEffect, useState } from 'react';
import { Translator } from '@genesync/translator-id-jp';

const translator = new Translator({...});

function App() {
  const [user, setUser] = useState(null);
  const [translations, setTranslations] = useState([]);

  useEffect(() => {
    translator.getCurrentUser().then(setUser);
    translator.getTranslations().then(setTranslations);
  }, []);

  const doTranslate = async (text) => {
    const res = await translator.translate({ input_text: text, direction: 'indonesia-japanese' });
    setTranslations(prev => [res, ...prev]);
  };

  return (
    <div>
      {user ? <button onClick={() => translator.signOut()}>Logout</button>
            : <button onClick={() => translator.signInWithGoogle()}>Login</button>}
      {/* form input, display hasil */}
    </div>
  );
}
```

---

### 📘 Ringkasan API

| Fungsi               | Keterangan              |
| -------------------- | ----------------------- |
| `signInWithGoogle()` | Login via Google OAuth  |
| `getCurrentUser()`   | Ambil user saat ini     |
| `translate()`        | Proses terjemahan utama |
| `getTranslations()`  | Ambil histori user      |
| `signOut()`          | Logout                  |

---

### 🧭 Langkah Selanjutnya

* Tambahin fitur auto-translate saat ngetik
* Tambahin pilihan bahasa Inggris ke Jepang
* Support dark mode UI?
* PR atau issue? Yuk open aja!

---

### 🧾 Lisensi

MIT. Dipakai boleh, dijual juga boleh — asal tetap manfaat buat umat 🙌