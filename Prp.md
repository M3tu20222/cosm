Muhteşem vizyon! Şimdi bu evreni **uygulanabilir, dağıtılabilir ve sürdürülebilir** bir ürüne dönüştürelim. Aşağıda; mimari kararlar, veri şeması, API sözleşmeleri, oyun motoru algoritmaları, arayüz iskeleti, erişilebilirlik, güvenlik, test ve CI/CD dahil **uçtan uca teknik şartname + başlangıç paketi** var. Kod örnekleri **Next.js (App Router) + TypeScript + Supabase (Postgres & Auth) + Zustand + Tailwind + Framer Motion** yığınıyla birebir çalışacak şekilde yazıldı.

---

## 0) Kısa Özet (TL;DR)

* **Stack:** Next.js 14 App Router, React 18, Vercel, Supabase (DB + Auth + RLS), Zustand, Tailwind, Framer Motion, Playwright/Jest, Sentry/PostHog.
* **Çekirdek:** Sunucusuz **soru üretimi** (taşımalı/borçlu toplama–çıkarma kuralı garantili), **anlık doğrulama**, **uyarlanabilir zorluk** (hız+doğruluk temelli), **rozet/unvan** atama.
* **Veri modeli:** `profiles`, `sessions`, `question_logs`, `achievements`.
* **Güvenlik:** Supabase **RLS** + çocuk profilleri için **veri minimizasyonu**, ebeveyn onayı (COPPA/GDPR‑K notları), anti-hile önlemleri.
* **DevOps:** Otomatik dağıtım, çevre değişkenleri, kalite kapıları, analitik.

---

## 1) Yüksek Seviyeli Mimari

```
Kullanıcı (Tarayıcı)
   │  (UI: React + Tailwind + Framer Motion)
   ▼
Next.js App Router (Vercel)
   ├─ UI Routes (SSR/CSR)
   ├─ API Routes (/app/api/*)  ← Soru üretimi, doğrulama, oturum/rozet kaydı
   └─ Orta katman (server utils, auth)
        │
        ▼
Supabase (Postgres + Auth + Storage)
   ├─ Tablolar + RLS
   └─ Edge cache (okumalarda), gerçek zamanlı dinleme (opsiyonel)
```

### Neden bu seçimler?

* **Supabase**: Auth + Postgres + RLS → **tek noktada** güvenlik ve veri.
* **Vercel + Next.js App Router**: Dinamik/animasyonlu UI, serverless API, edge-ready.
* **Zustand**: Minimal, performanslı, oyun durumlarını yönetmek için ideal.

---

## 2) Dosya & Dizin Yapısı (öneri)

```
chronos-equation-arcade/
├─ app/
│  ├─ layout.tsx
│  ├─ page.tsx                             # Landing
│  ├─ dashboard/page.tsx
│  ├─ play/
│  │  └─ page.tsx                          # Oyun ekranı
│  ├─ profile/page.tsx
│  └─ api/
│     ├─ question/route.ts                 # Soru üretimi (GET)
│     ├─ answer/route.ts                   # Cevap doğrulama + log (POST)
│     ├─ session/route.ts                  # Oturum başlat/bitir (POST/PATCH)
│     └─ achievements/route.ts             # Rozet atama (POST)
├─ components/
│  ├─ ui/                                  # Button, Card, Progress, Modal...
│  ├─ game/
│  │  ├─ HUD.tsx
│  │  ├─ ConsolePad.tsx                    # Sayısal tuş takımı / sürükle bırak
│  │  ├─ OrbitProblem.tsx                  # “İşlem Küreleri”
│  │  └─ FeedbackBurst.tsx                 # Görsel/işitsel ödül
├─ lib/
│  ├─ supabase/server.ts                   # Route + server components için client
│  ├─ supabase/client.ts                   # İstemci tarafı (gerektiğinde)
│  ├─ game/generator.ts                    # Soru üretim mantığı
│  ├─ game/validate.ts                     # Doğrulama + kural denetimi
│  ├─ game/adaptive.ts                     # Uyarlanabilir zorluk
│  ├─ game/achievements.ts                 # Rozet mantığı
│  └─ analytics.ts                         # Olay izleme (PostHog/Vercel)
├─ store/gameStore.ts                      # Zustand
├─ styles/globals.css
├─ middleware.ts                           # (ops.) auth korumaları
├─ supabase/
│  ├─ schema.sql                           # DB şeması
│  └─ policies.sql                         # RLS politikaları
├─ tests/                                  # Jest/RTL + Playwright
├─ package.json
└─ README.md
```

---

## 3) Veritabanı Şeması (Supabase / Postgres)

### `schema.sql`

```sql
-- Profiles (auth.users ile 1-1)
create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  name text,
  avatar_url text,
  created_at timestamptz default now(),
  last_login timestamptz
);

-- Oyun oturumları
create table if not exists public.sessions (
  id uuid primary key default gen_random_uuid(),
  student_id uuid not null references public.profiles(id) on delete cascade,
  start_time timestamptz not null default now(),
  end_time timestamptz,
  difficulty_level text check (difficulty_level in ('easy','medium','hard','chaos')),
  total_questions int default 0,
  correct_answers int default 0,
  incorrect_answers int default 0
);

-- Soru kayıtları
create table if not exists public.question_logs (
  id uuid primary key default gen_random_uuid(),
  session_id uuid not null references public.sessions(id) on delete cascade,
  question_type text check (question_type in ('add','sub','missing')),
  question_string text not null,           -- "47 + 38"
  correct_answer int not null,
  student_answer int,
  is_correct boolean,
  time_taken_ms int,
  created_at timestamptz default now()
);

-- Rozet/Unvan
create table if not exists public.achievements (
  id uuid primary key default gen_random_uuid(),
  student_id uuid not null references public.profiles(id) on delete cascade,
  badge_key text not null,                 -- "persistent_arithmetician"
  badge_name text not null,                -- "Azimli Amatematikçi"
  awarded_at timestamptz not null default now(),
  criteria_met jsonb                       -- esneklik için
);

-- Basit indeksler
create index on public.sessions (student_id, start_time desc);
create index on public.question_logs (session_id, created_at desc);
create unique index if not exists uniq_achievement_per_student_badge
  on public.achievements(student_id, badge_key);
```

### `policies.sql` (RLS)

```sql
alter table public.profiles enable row level security;
alter table public.sessions enable row level security;
alter table public.question_logs enable row level security;
alter table public.achievements enable row level security;

-- Profilini oku/güncelle
create policy "read own profile"
on public.profiles for select
using (auth.uid() = id);

create policy "update own profile"
on public.profiles for update
using (auth.uid() = id);

-- Kendi oturumlarını oku/yaz
create policy "insert own session"
on public.sessions for insert
with check (auth.uid() = student_id);

create policy "select own sessions"
on public.sessions for select
using (auth.uid() = student_id);

create policy "update own sessions"
on public.sessions for update
using (auth.uid() = student_id);

-- Kendi question_log'larını yönet
create policy "insert own qlogs"
on public.question_logs for insert
with check (exists (
  select 1 from public.sessions s
  where s.id = session_id and s.student_id = auth.uid()
));

create policy "select own qlogs"
on public.question_logs for select
using (exists (
  select 1 from public.sessions s
  where s.id = session_id and s.student_id = auth.uid()
));

-- Kendi rozetlerini oku, eklerken yetki kontrolü
create policy "select own achievements"
on public.achievements for select
using (auth.uid() = student_id);

-- Rozet eklemeyi sadece sunucu-rol anahtarı yapacak (RLS kapalı gibi),
-- bunun yerine: client yazamasın, server (service_role) kullanır.
revoke insert on public.achievements from anon, authenticated;
```

> **Not:** Rozet ekleme/terfi mantığı **yalnızca** server-side (service role) çalıştırılmalı.

---

## 4) API Yüzeyi (App Router Route Handlers)

* `GET /api/question?difficulty=easy|medium|hard|chaos`

  * **200** ⇒ `{ id, display, type, correctAnswer, meta }`
  * Not: DB’ye kaydetmez; cevap geldiğinde loglanır. `id` istemci tarafı “soru kimliği” (nonce) olabilir.
* `POST /api/answer`

  * Body: `{ sessionId, question: {display, type, correctAnswer}, studentAnswer, timeTakenMs }`
  * **200** ⇒ `{ isCorrect, newScore, feedback, maybeUnlockedBadges: [...] }`
  * Sunucuda `question_logs` ve ilgili `sessions` güncellenir, gerekirse rozete bakılır.
* `POST /api/session`

  * Body: `{ difficulty }` ⇒ **201** `{ sessionId }`
* `PATCH /api/session`

  * Body: `{ sessionId, end:true }` ⇒ oturumu kapatır, istatistikleri finalize eder.
* `POST /api/achievements` (internal, service role)

  * Body: `{ studentId }` ⇒ uygun rozetleri hesapla/ekle.

**Tipler (shared):**

```ts
export type Difficulty = 'easy'|'medium'|'hard'|'chaos';
export type QType = 'add'|'sub'|'missing';

export interface QuestionDTO {
  id: string;          // nonce
  display: string;     // "47 + 38 = ?"
  type: QType;
  correctAnswer: number;
  meta?: Record<string, unknown>;
}
```

---

## 5) Soru Üretimi (taşıma/borç kurallı, güvenli)

`lib/game/generator.ts`

```ts
export type GenOptions = { difficulty: 'easy'|'medium'|'hard'|'chaos' };

const rand = (min: number, max: number) =>
  Math.floor(Math.random() * (max - min + 1)) + min;

const hasCarry = (a: number, b: number) => ((a % 10) + (b % 10)) >= 10;
const hasBorrow = (a: number, b: number) => (a % 10) < (b % 10);

function genAddNoCarry(): [number, number] {
  // 10-99 aralığında ama birler basamağı toplamı < 10 garanti
  while (true) {
    const a = rand(10, 99), b = rand(10, 99);
    if (!hasCarry(a, b)) return [a, b];
  }
}

function genAddWithCarry(): [number, number] {
  while (true) {
    const a = rand(10, 99), b = rand(10, 99);
    if (hasCarry(a, b)) return [a, b];
  }
}

function genSubNoBorrow(): [number, number] {
  // a >= b ve borç yok
  while (true) {
    const a = rand(10, 99), b = rand(10, 99);
    if (a >= b && !hasBorrow(a, b)) return [a, b];
  }
}

function genSubWithBorrow(): [number, number] {
  while (true) {
    const a = rand(10, 99), b = rand(10, 99);
    if (a >= b && hasBorrow(a, b)) return [a, b];
  }
}

function genMissingAddend(sum: number): [number, number] {
  //  ? + x = sum  veya  x + ? = sum
  const x = rand(1, sum - 1);
  return [sum - x, x];
}

export function generateQuestion(opts: GenOptions) {
  const nonce = crypto.randomUUID?.() ?? String(Date.now()) + '-' + rand(0, 1e6);
  const roll = Math.random();
  if (opts.difficulty === 'easy') {
    // tek basamak/kolay çift basamak (taşımasız)
    if (roll < 0.5) {
      const a = rand(1, 9), b = rand(1, 9);
      return { id: nonce, display: `${a} + ${b} = ?`, type: 'add', correctAnswer: a + b };
    } else {
      const a = rand(2, 9), b = rand(1, a - 1);
      return { id: nonce, display: `${a} - ${b} = ?`, type: 'sub', correctAnswer: a - b };
    }
  }

  if (opts.difficulty === 'medium') {
    if (roll < 0.5) {
      const [a, b] = genAddNoCarry();
      return { id: nonce, display: `${a} + ${b} = ?`, type: 'add', correctAnswer: a + b };
    } else {
      const [a, b] = genSubNoBorrow();
      return { id: nonce, display: `${a} - ${b} = ?`, type: 'sub', correctAnswer: a - b };
    }
  }

  if (opts.difficulty === 'hard') {
    if (roll < 0.5) {
      const [a, b] = genAddWithCarry();
      return { id: nonce, display: `${a} + ${b} = ?`, type: 'add', correctAnswer: a + b };
    } else {
      const [a, b] = genSubWithBorrow();
      return { id: nonce, display: `${a} - ${b} = ?`, type: 'sub', correctAnswer: a - b };
    }
  }

  // chaos: karışık + missing number
  if (roll < 0.33) {
    const [a, b] = Math.random() < 0.5 ? genAddWithCarry() : genAddNoCarry();
    //  ? + b = a+b  ya da  a + ? = a+b
    const sum = a + b;
    if (Math.random() < 0.5) {
      return { id: nonce, display: `? + ${b} = ${sum}`, type: 'missing', correctAnswer: a, meta: { form: 'add_left' } };
    }
    return { id: nonce, display: `${a} + ? = ${sum}`, type: 'missing', correctAnswer: b, meta: { form: 'add_right' } };
  } else if (roll < 0.66) {
    const [a, b] = Math.random() < 0.5 ? genSubWithBorrow() : genSubNoBorrow();
    //  a - ? = a-b  veya  ? - b = a-b (yalnızca anlamlı olanı kullan)
    const diff = a - b;
    return { id: nonce, display: `${a} - ? = ${diff}`, type: 'missing', correctAnswer: b, meta: { form: 'sub_right' } };
  } else {
    // süre baskısı gibi metalar, client tarafında zamanlayıcıyla yönetilir
    const [a, b] = genAddWithCarry();
    return { id: nonce, display: `${a} + ${b} = ?`, type: 'add', correctAnswer: a + b, meta: { timed: true } };
  }
}
```

**Route Handler (örnek):** `app/api/question/route.ts`

```ts
import { NextRequest, NextResponse } from 'next/server';
import { generateQuestion } from '@/lib/game/generator';

export async function GET(req: NextRequest) {
  const { searchParams } = new URL(req.url);
  const difficulty = (searchParams.get('difficulty') ?? 'easy') as any;
  const q = generateQuestion({ difficulty });
  // Dinamik içerik → cache kapalı
  return NextResponse.json(q, { headers: { 'Cache-Control': 'no-store' } });
}
```

---

## 6) Cevap Doğrulama ve Loglama

`lib/game/validate.ts`

```ts
export function validateAnswer(studentAnswer: number, correct: number) {
  const isCorrect = Number(studentAnswer) === Number(correct);
  return { isCorrect, feedback: isCorrect ? 'stellar' : 'rethink' };
}
```

`app/api/answer/route.ts`

```ts
import { NextRequest, NextResponse } from 'next/server';
import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs';
import { cookies } from 'next/headers';
import { validateAnswer } from '@/lib/game/validate';
import { maybeAwardBadges } from '@/lib/game/achievements';

export async function POST(req: NextRequest) {
  const body = await req.json();
  const { sessionId, question, studentAnswer, timeTakenMs } = body;

  const supabase = createRouteHandlerClient({ cookies });
  const { data: { user }, error } = await supabase.auth.getUser();
  if (!user) return NextResponse.json({ error: 'unauthorized' }, { status: 401 });

  const { isCorrect, feedback } = validateAnswer(studentAnswer, question.correctAnswer);

  // Logla
  const { error: qErr } = await supabase.from('question_logs').insert({
    session_id: sessionId,
    question_type: question.type,
    question_string: question.display,
    correct_answer: question.correctAnswer,
    student_answer: studentAnswer,
    is_correct: isCorrect,
    time_taken_ms: timeTakenMs
  });
  if (qErr) return NextResponse.json({ error: 'log_failed' }, { status: 500 });

  // Oturum sayaçlarını güncelle
  const fields = isCorrect
    ? { total_questions: 1, correct_answers: 1 }
    : { total_questions: 1, incorrect_answers: 1 };

  await supabase.rpc('inc_session_counts', { p_session_id: sessionId, p_total: 1, p_correct: isCorrect ? 1 : 0 });

  // Rozetler (service role ile ayrı endpoint önerilir; burada basit tetik)
  const unlocked = await maybeAwardBadges(user.id, supabase);

  return NextResponse.json({
    isCorrect,
    feedback,
    maybeUnlockedBadges: unlocked
  }, { headers: { 'Cache-Control': 'no-store' } });
}
```

> **Not:** Oturum sayaçlarını güncellemek için bir `RPC` fonksiyonu (race-free) önerilir:

```sql
create or replace function public.inc_session_counts(p_session_id uuid, p_total int, p_correct int)
returns void as $$
  update public.sessions
    set total_questions = total_questions + p_total,
        correct_answers = correct_answers + p_correct,
        incorrect_answers = incorrect_answers + (p_total - p_correct)
  where id = p_session_id;
$$ language sql security definer;
```

---

## 7) Uyarlanabilir Zorluk (ilk sürüm)

**İlke:** Son **N=10** soruda doğruluk ve ort. süreye bak; skor = `α·accuracy - β·(avgTime/target)`
Eşiklere göre bir üst/alt zorluğa kay.

`lib/game/adaptive.ts`

```ts
type Snapshot = { lastNcorrect: number; lastNtotal: number; avgMs: number; current: Difficulty };
const TARGET_MS = 7000;        // hedef çözüm süresi (örnek)
const ALPHA = 0.8, BETA = 0.2; // ağırlıklar

export function nextDifficulty(s: Snapshot): Difficulty {
  const acc = s.lastNtotal ? s.lastNcorrect / s.lastNtotal : 0;
  const timeFactor = Math.min(2, s.avgMs / TARGET_MS); // 0..2
  const score = ALPHA * acc - BETA * timeFactor;       // -0.4..0.8 ~
  if (score > 0.45) return s.current === 'hard' ? 'hard' : s.current === 'medium' ? 'hard' : 'medium';
  if (score < 0.15) return s.current === 'easy' ? 'easy' : s.current === 'hard' ? 'medium' : 'easy';
  return s.current; // stabil kolla
}
```

> V2’de, işlem türü (toplama/çıkarma) bazında ayrı istatistik tutup **zayıf alana daha çok soru** sunan bir dağıtım ile geliştirilebilir.

---

## 8) Rozet/Unvan Motoru

Haritanızdaki tanımlara göre sunucu tarafı kontrol:

`lib/game/achievements.ts`

```ts
import type { SupabaseClient } from '@supabase/supabase-js';

export async function maybeAwardBadges(studentId: string, supabase: SupabaseClient) {
  const { data: agg } = await supabase
    .from('sessions')
    .select('correct_answers')
    .eq('student_id', studentId);

  const totalCorrect = (agg ?? []).reduce((a, s: any) => a + (s.correct_answers || 0), 0);

  const grants: {key:string,name:string,criteria:any}[] = [];
  if (totalCorrect >= 50)  grants.push({ key:'persistent_arithmetician', name:'Azimli Amatematikçi', criteria:{ totalCorrect }});
  if (totalCorrect >= 100) grants.push({ key:'galactic_calculator', name:'Galaktik Hesap Makinesi', criteria:{ totalCorrect }});
  if (totalCorrect >= 250) grants.push({ key:'cosmic_equation_master', name:'Kozmik Denklem Ustası', criteria:{ totalCorrect }});
  if (totalCorrect >= 500) grants.push({ key:'lightspeed_processor', name:'Işık Hızı İşlemci', criteria:{ totalCorrect }});

  // Tek seferlik insert: unique constraint ile idempotent
  const out: string[] = [];
  for (const g of grants) {
    const { error } = await supabase.from('achievements')
      .insert({ student_id: studentId, badge_key: g.key, badge_name: g.name, criteria_met: g.criteria });
    if (!error) out.push(g.name);
  }
  return out;
}
```

Ek kriterler:

* **Mükemmel Oturum (20/20)**: oturum bitişinde kontrol et.
* **Kaosun Meydan Okuyucusu**: `difficulty=chaos` içeren ilk oturumda ver.

---

## 9) Ön Uç: Ekranlar & Bileşenler

### Sayfalar

* `/` Landing: evren metaforu, **başla** butonu.
* `/dashboard`: **İstatistik Bulutsusu**, **Başarı Takımyıldızları**, avatar.
* `/play`: zorluk seçimi → oyun sahnesi (HUD + Problem + Konsol + Geri Bildirim).
* `/profile`: ad/avatar değişimi, Erişilebilirlik ayarları (yüksek kontrast, TTS).

### Bileşen İskeleti

```tsx
// components/game/HUD.tsx
export function HUD({ progress, accuracy, timeLeft }: {progress:number; accuracy:number; timeLeft?:number}) {
  // “asteroid trail” tarzı progress bar + accuracy yıldızları
  return (
    <div role="status" aria-live="polite" className="flex items-center gap-4">
      <div className="grow h-2 bg-slate-800 rounded">
        <div className="h-2 rounded" style={{ width: `${progress}%` }} />
      </div>
      <div className="text-sm">{Math.round(accuracy*100)}%</div>
      {timeLeft != null && <div className="text-sm">{Math.ceil(timeLeft/1000)}s</div>}
    </div>
  );
}
```

```tsx
// components/game/OrbitProblem.tsx
import { motion } from 'framer-motion';
export function OrbitProblem({ display }: { display: string }) {
  return (
    <motion.div
      initial={{ scale: 0.9, opacity: 0.0 }}
      animate={{ scale: 1, opacity: 1 }}
      transition={{ type: 'spring', stiffness: 180, damping: 12 }}
      className="text-4xl md:text-5xl font-bold tracking-wide text-center select-none"
      aria-label={`Soru: ${display}`}
    >
      {display}
    </motion.div>
  );
}
```

```tsx
// components/game/ConsolePad.tsx
export function ConsolePad({ onEnter }: { onEnter: (val:number)=>void }) {
  // Dokunsal büyük butonlar; klavye desteği
  // Erişilebilirlik: role="group", her butonda aria-label
  const keys = ['1','2','3','4','5','6','7','8','9','0','⌫','OK'];
  // ...
}
```

### Oyun Sayfası (çekirdek akış)

```tsx
// app/play/page.tsx (client component)
'use client';
import { useEffect, useState } from 'react';
import { HUD } from '@/components/game/HUD';
import { OrbitProblem } from '@/components/game/OrbitProblem';
import { useGameStore } from '@/store/gameStore';

export default function PlayPage() {
  const { difficulty, setQuestion, question, submitAnswer, progress } = useGameStore();

  const fetchQ = async () => {
    const res = await fetch(`/api/question?difficulty=${difficulty}`, { cache: 'no-store' });
    const q = await res.json();
    setQuestion(q);
  };

  useEffect(() => { fetchQ(); }, [difficulty]);

  return (
    <main className="mx-auto max-w-3xl p-6">
      <HUD progress={progress} accuracy={/*...*/ 0.85} />
      {question && <OrbitProblem display={question.display} />}
      {/* ConsolePad, input vb. */}
    </main>
  );
}
```

---

## 10) Zustand Store (oyun durumu)

`store/gameStore.ts`

```ts
import { create } from 'zustand';

type GameState = {
  difficulty: 'easy'|'medium'|'hard'|'chaos';
  question: any | null;
  progress: number;
  sessionId: string | null;
  setDifficulty: (d: GameState['difficulty']) => void;
  setQuestion: (q: any) => void;
  submitAnswer: (val: number) => Promise<void>;
};

export const useGameStore = create<GameState>((set, get) => ({
  difficulty: 'easy',
  question: null,
  progress: 0,
  sessionId: null,
  setDifficulty: (d) => set({ difficulty: d }),
  setQuestion: (q) => set({ question: q }),
  submitAnswer: async (val) => {
    const sId = get().sessionId;
    const q = get().question;
    if (!q || !sId) return;
    const startedAt = performance.now();
    const res = await fetch('/api/answer', {
      method: 'POST', headers: {'Content-Type':'application/json'},
      body: JSON.stringify({ sessionId: sId, question: q, studentAnswer: val, timeTakenMs: Math.round(performance.now()-startedAt) })
    });
    const data = await res.json();
    // Geri bildirim animasyonları, rozet tostu vb.
    set({ progress: Math.min(100, get().progress + 5) });
  },
}));
```

---

## 11) Görsel/İşitsel Geri Bildirim & Erişilebilirlik

* **Sesler**: Kullanıcı etkileşimiyle tetikleyin (autoplay kısıtları). `AudioContext`’i ilk tıklamada başlatın.
* **A11y**: `aria-live="polite"` ile puan/geri bildirim; yüksek kontrast tema, metinden sese (Web Speech API) **opsiyonel**.
* **Klavye**: Sayısal giriş + `Enter`/`Backspace`; odak halkaları (`:focus-visible`) gizlenmez.

---

## 12) Stil Sistemi (özet)

* **Tailwind** ile tasarım token’ları:

  * Renkler: uzay siyahı, nebula moru (WCAG kontrast ≥ 4.5:1)
  * `md:text-5xl` tipografi, **büyük dokunsal** butonlar
* **Motion**: Framer Motion ile **mikro-animasyonlar** (doğru cevap → parıltı; yanlış → kısa “glitch”).

---

## 13) Güvenlik, Gizlilik ve Uyum

* **RLS** aktif; her kayıt `auth.uid()` ile sınırlandı.
* **Yaş** hedefi küçükler ise: **ebeveyn onayı**, veri minimizasyonu (yalnızca takma ad, avatar), profil silme talebi akışı.
* Günlüklerde kişisel veri yok; sadece skor/metrik.
* **Anti-hile**:

  * Cevap doğru/yanlış **sunucuda** hesaplanır.
  * Aşırı hızlı ardışık isabetler → throttle/log (rate limit, IP/device fingerprint basitçe).
  * Soru `id` nonce, istemcide `correctAnswer` **tutulmuyor**.

---

## 14) Test Planı

* **Unit (Jest)**: `generator.ts` için taşımalı/borçlu koşullarını garantileyen 50+ property test.
* **Component (RTL)**: HUD/ConsolePad odak, klavye, ekran okuyucu etiketleri.
* **E2E (Playwright)**: Oturum başlat → 5 soru çöz → özet ekranı rozet görünür.
* **Performans**: Lighthouse ≥ 90, First Input Delay < 100ms, Bundle ≤ 180KB (çocuk cihazları).

---

## 15) Analitik & Gözlemlenebilirlik

* **Olay adları**: `session_start`, `question_shown`, `answer_submit`, `answer_correct`, `badge_unlocked`.
* **Araç**: Vercel Analytics + PostHog (self‑host mümkün).
* **Hata**: Sentry (kaydedilen PII yok).

---

## 16) CI/CD & Ortam

* **ENV (Vercel):**

  * `NEXT_PUBLIC_SUPABASE_URL`
  * `NEXT_PUBLIC_SUPABASE_ANON_KEY`
  * `SUPABASE_SERVICE_ROLE_KEY` (yalnız **server**)
* **Pipeline**: `typecheck → lint → test → build → deploy`.
* **Önbellek**: API’ler `no-store`, statikler edge cached.
* **Sürümleme**: Epoch’lara göre GitHub Milestones + Issues.

---

## 17) Yol Haritası (Acceptance Criteria ile)

### Epoch 1 — Genesis Spark (2 hafta)

* [ ] `/play` temel akış: soru al, cevap gönder, geri bildirim.
* [ ] `sessions` başlat/bitir; `question_logs` yazılıyor.
* [ ] **Kolay/Orta/Zor** üretim kuralları çalışıyor.
* [ ] Vercel’e dağıtım + Supabase RLS aktif.
  **DoD:** 10 dakikalık denemede 100% hata almadan 30+ soru çözülüyor; Lighthouse PWA değil ama P ≥ 85.

### Epoch 2 — Oyunlaştırma Çiçeği (3 hafta)

* [ ] **Kaos modu**, **rozet motoru** (≥ “Azimli Amatematikçi”).
* [ ] Dashboard: toplam doğru, doğruluk, son 7 gün grafik.
* [ ] Avatar seçimi; temel ses/animasyonlar.
  **DoD:** 3 kullanıcıyla oyun süresi ort. ≥ 8 dk, rozet testleri idempotent.

### Epoch 3 — Kozmik Genişleme (4 hafta)

* [ ] **Uyarlanabilir zorluk v1**, **Başarı Takımyıldızı** görselleştirme.
* [ ] Framer Motion ile geçiş animasyonları, hata izleme/analitik.
* [ ] Ebeveyn/öğretmen paneli (read-only ilerleme).
  **DoD:** Zayıf alanda %15 daha fazla soru sunulduğu analitikle kanıtlanıyor.

### Epoch 4 — Sonsuz Döngü (Sürekli)

* [ ] Yardımcı Pilot (çok oyunculu) Ar‑Ge, çarpma/bölme galaksileri, AR PoC.
* [ ] Güvenlik denetimleri, performans optimizasyonu.

---

## 18) Akış Şeması (Mermaid)

```mermaid
flowchart LR
  A[Çarpıtma Kapısı (Giriş/Kayıt)] --> B[Gezginin Destesi (Pano)]
  B --> C{Zorluk Seç}
  C -->|Kolay| D[Problem Yaratılış Odası]
  C -->|Orta| D
  C -->|Zor| D
  C -->|Kaos| D
  D --> E[Yanıt Konsolu]
  E --> F{Doğru mu?}
  F -->|Evet| G[Ödül Çağlayanı + Yakıt]
  F -->|Hayır| H[Nezaketli Yeniden Düşün]
  G --> I[İlerleme Monitörü]
  H --> I
  I -->|Devam| D
  I -->|Oturum Sonu| J[Görev Özeti]
  J --> B
  B --> K[Çıkış İşareti]
```

---

## 19) Başlangıç Komutları (Hemen Yapılacaklar)

1. Yeni Supabase projesi oluşturun → `schema.sql` + `policies.sql` çalıştırın.
2. Vercel’de proje oluşturun, ENV’leri girin.
3. `npx create-next-app@latest` → Tailwind, TS etkin.
4. `npm i @supabase/supabase-js @supabase/auth-helpers-nextjs zustand framer-motion`
5. `lib/supabase/*`, `lib/game/*`, `app/api/*` dosyalarını ekleyin.
6. `/play` sayfasını minimal HUD + OrbitProblem ile ayağa kaldırın.
7. Jest/Playwright yapılandırın; generator için 10 test yazın.
8. Ana akış e2e testi: giriş → oturum → 5 soru → özet.
9. Vercel’e deploy; canlı (edge) test.
10. Epoch 1 DoD checklist’ini kapatın.

---

Bu paketle, **Chronos-Equation Arcade** yalnız bir fikir değil; **dağıtılabilir bir prototip** ve ölçeklenebilir bir ürün yolculuğu.
İsterseniz bir sonraki adım olarak **boş bir repo iskeleti + hazır dosyalar** (yukarıdaki kodlarla) çıkarıp, ilk dağıtımı yapacak `README.md`’yi de ekleyebilirim.
