<script lang="ts">
  import { onMount, tick } from 'svelte';
  import { pageFonts } from '$lib/fonts.svelte';
  import { player } from '$lib/player.svelte';
  import { sample } from '$lib/script-sample';
  import { SCRIPTS, settings, type Script, type WordMeaning } from '$lib/settings.svelte';
  import { THEMES } from '$lib/themes';
  import { translations } from '$lib/translations.svelte';
  import { suggestedLanguage } from '$lib/languages';
  import { deviceRegion } from '$lib/region.svelte';
  import { ui } from '$lib/ui.svelte';

  const STEPS = ['Look', 'Reading', 'Translation', 'Ready'] as const;
  let step = $state(0);
  let card = $state<HTMLElement>();

  const SIZES = [0.9, 1, 1.1, 1.3];
  const MEANINGS: { id: WordMeaning; name: string }[] = [
    { id: 'hover', name: 'On hover' },
    { id: 'below', name: 'Under each word' },
    { id: 'off', name: 'Off' }
  ];

  // the language of the chosen translation (0 is the Arabic alone)
  const language = $derived(settings.translation === 0 ? '' : (translations.list.find((t) => t.id === settings.translation)?.language ?? 'English'));
  const inLanguage = $derived(translations.list.filter((t) => t.language === language));
  const languages = $derived(translations.grouped.map(([l, list]) => ({ name: l, count: list.length })));
  let find = $state('');
  const shown = $derived.by(() => {
    const q = find.trim().toLowerCase();
    return q ? languages.filter((l) => l.name.toLowerCase().includes(q)) : languages;
  });
  /** the chosen language scrolls into view in its list (a language picked by default is not at the top) */
  function reveal(node: HTMLElement) {
    node.querySelector('.on')?.scrollIntoView({ block: 'center' });
  }

  function setTranslation(id: number) {
    settings.translation = id;
    player.refreshText();
  }
  function pickLanguage(l: string) {
    if (!l) return setTranslation(0);
    const options = translations.list.filter((t) => t.language === l);
    // English keeps the translation that comes with the app; Bengali starts with Sheikh Mujibur Rahman's
    const first = l === 'English' ? 20 : l === 'Bengali' ? 163 : 0;
    setTranslation(options.find((t) => t.id === first)?.id || options[0]?.id || settings.translation);
  }

  // Start from the language the device points to (Bengali on a Bangladeshi system), once the list is in. The region
  // is looked up at startup (region.svelte) so this does not wait for it and never delays the translation step.
  let suggested = false;
  $effect(() => {
    if (suggested || !translations.grouped.length || !deviceRegion.ready) return;
    suggested = true;
    const want = suggestedLanguage(undefined, deviceRegion.region);
    const name = want && translations.grouped.find(([l]) => l.toLowerCase() === want)?.[0];
    if (name && settings.translation === 20) pickLanguage(name);
  });

  function setScript(id: Script) {
    settings.script = id;
    if (id === 'mushaf') settings.pageType = 'madani';
    if (id === 'indopak') settings.pageType = 'indopak';
  }
  function finish() {
    try {
      localStorage.setItem('quran.welcomed', '1');
    } catch {
      /* it may show again next time */
    }
    ui.welcome = false;
  }
  const go = (n: number) => {
    step = Math.min(STEPS.length - 1, Math.max(0, n));
    tick().then(() => card?.querySelector<HTMLElement>('button.pri')?.focus());
  };

  onMount(() => {
    translations.load();
    pageFonts.ensure([1]); // the Madani Mushaf sample is page 1 in its own font
    card?.querySelector<HTMLElement>('button.pri')?.focus();
  });
  function key(e: KeyboardEvent) {
    if (e.key === 'Escape') {
      e.stopPropagation();
      finish();
    }
  }
</script>

<svelte:window onkeydowncapture={key} />

<div class="scrim" role="presentation">
  <div class="card" bind:this={card} role="dialog" aria-modal="true" aria-labelledby="w-t">
    <header>
      <ol aria-label="Setup progress">
        {#each STEPS as s, i (s)}<li class:on={i === step} class:done={i < step} aria-current={i === step ? 'step' : undefined}><span>{i + 1}</span>{s}</li>{/each}
      </ol>
      <button class="skip" onclick={finish}>Skip setup</button>
    </header>

    {#if step === 0}
      <h2 id="w-t">Welcome. Choose how it looks.</h2>
      <p class="sub">Everything here can be changed later in Settings, the gear at the top right.</p>
      <div class="row auto" role="radiogroup" aria-label="Match system theme">
        <button class="chip" role="radio" aria-checked={settings.theme === 'auto'} class:on={settings.theme === 'auto'} onclick={() => (settings.theme = 'auto')}>Match system (light or dark)</button>
      </div>
      <div class="themes" role="radiogroup" aria-label="Theme">
        {#each THEMES as t (t.id)}
          <button class="th" role="radio" aria-checked={settings.theme === t.id} class:on={settings.theme === t.id} onclick={() => (settings.theme = t.id)}>
            <span class="sw" style:background={t.bg}><span class="ink" style:color={t.ink}>بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ</span><i style:background={t.accent}></i></span><b>{t.name}</b>
          </button>
        {/each}
      </div>
      <h3>Interface size</h3>
      <div class="row" role="radiogroup" aria-label="Interface size">
        {#each SIZES as u (u)}
          <button class="chip" role="radio" aria-checked={settings.uiScale === u} class:on={settings.uiScale === u} onclick={() => (settings.uiScale = u)}>{u === 1 ? 'Default' : `${Math.round(u * 100)}%`}</button>
        {/each}
      </div>
    {:else if step === 1}
      <h2 id="w-t">How do you like to read?</h2>
      <p class="sub">Start with a verse at a time with its meaning, or with the printed Mushaf page.</p>
      <div class="modes" role="radiogroup" aria-label="Reading mode">
        <button class="mode" role="radio" aria-checked={settings.mode === 'verse'} class:on={settings.mode === 'verse'} onclick={() => (settings.mode = 'verse')}>
          <b>Verse by Verse</b><span>Each verse with its translation and tools.</span>
        </button>
        <button class="mode" role="radio" aria-checked={settings.mode === 'reading'} class:on={settings.mode === 'reading'} onclick={() => (settings.mode = 'reading')}>
          <b>Reading</b><span>The pages as in the printed Mushaf.</span>
        </button>
      </div>
      <h3>Arabic style</h3>
      <div class="scripts" role="radiogroup" aria-label="Arabic style">
        {#each SCRIPTS as s (s.id)}
          <button class="sc" role="radio" aria-checked={settings.script === s.id} class:on={settings.script === s.id} onclick={() => setScript(s.id)}>
            <span class="ar" dir="rtl" lang="ar" style:font-family={s.id === 'mushaf' ? 'QCF1' : s.family}>
              {#if s.id === 'tajweed'}{@html sample('tajweed')}{:else}{sample(s.id)}{/if}
            </span>
            <b>{s.name}</b><small>{s.hint}</small>
          </button>
        {/each}
      </div>
    {:else if step === 2}
      <h2 id="w-t">Choose your translation language</h2>
      <p class="sub">This is the language of the <b>translation</b> shown under each verse and of the word-by-word meanings. It does not change the app itself, which stays in English.</p>
      {#if translations.list.length}
        <div class="duo">
          <section aria-label="Translation language">
            <h3>Translation language</h3>
            <div class="find">
              <svg aria-hidden="true" viewBox="0 0 20 20" width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><circle cx="9" cy="9" r="5.5" /><path d="m13.5 13.5 3.5 3.5" /></svg>
              <input bind:value={find} placeholder="Search {languages.length} translation languages" aria-label="Search translation languages" />
            </div>
            <div class="list" role="radiogroup" aria-label="Translation language" {@attach reveal}>
              {#if !find.trim()}
                <button class="lang" class:on={!language} role="radio" aria-checked={!language} onclick={() => pickLanguage('')}>
                  <span>Arabic only</span><small>no translation</small>
                </button>
              {/if}
              {#each shown as l (l.name)}
                <button class="lang" class:on={l.name === language} role="radio" aria-checked={l.name === language} onclick={() => pickLanguage(l.name)}>
                  <span>{l.name}</span><small>{l.count}</small>
                </button>
              {:else}
                <p class="empty">No language matches “{find}”</p>
              {/each}
            </div>
          </section>
          <section aria-label="Translation">
            <h3>Choose a translation{language ? ` · ${language}` : ''}</h3>
            <div class="list tr" role="radiogroup" aria-label="Translation" {@attach reveal}>
              {#if language}
                {#each inLanguage as t (t.id)}
                  <button class="opt" class:on={t.id === settings.translation} role="radio" aria-checked={t.id === settings.translation} onclick={() => setTranslation(t.id)}>
                    <span class="who"><b>{t.name}</b>{#if t.author && t.author !== t.name}<small>{t.author}</small>{/if}</span>
                    <i class="dot" aria-hidden="true"></i>
                  </button>
                {/each}
              {:else}
                <p class="empty">Only the Arabic text is shown. Pick a translation language on the left to read a translation under each verse.</p>
              {/if}
            </div>
          </section>
        </div>
      {:else}
        <p class="note">The list of translations needs an internet connection. English (Saheeh International) is set for now; you can choose another in Settings later.</p>
      {/if}
      <h3>Word-by-word meanings</h3>
      <div class="row" role="radiogroup" aria-label="Word meanings">
        {#each MEANINGS as m (m.id)}
          <button class="chip" role="radio" aria-checked={settings.wordMeaning === m.id} class:on={settings.wordMeaning === m.id} onclick={() => (settings.wordMeaning = m.id)}>{m.name}</button>
        {/each}
      </div>
    {:else}
      <div class="ready">
        <i class="tick" aria-hidden="true"><svg viewBox="0 0 24 24" width="30" height="30" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="m5 12.5 4.5 4.5L19 7.5" /></svg></i>
        <div>
          <h2 id="w-t">You are ready.</h2>
          <p class="sub">The whole Quran is inside the app, so you can read without a connection. Here is where things are.</p>
        </div>
      </div>
      <ul class="guide">
        <li>
          <i aria-hidden="true"><svg viewBox="0 0 20 20" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><rect x="2.5" y="3.5" width="15" height="13" rx="2.5" /><path d="M7.5 3.5v13" /></svg></i>
          <div><b>Find a surah</b><span>Open the list at the top left. Type a place like <kbd>55:13</kbd> to jump to a verse, and star the surahs you read often.</span></div>
          <p class="keys"><kbd>B</kbd></p>
        </li>
        <li>
          <i aria-hidden="true"><svg viewBox="0 0 20 20" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 5h12M4 8.5h12M4 12h12M4 15.5h8" /></svg></i>
          <div><b>Two ways to read</b><span><b class="in">Verse by Verse</b> shows each verse with its translation. <b class="in">Reading</b> shows the printed Mushaf page. Switch at the top, in the middle.</span></div>
        </li>
        <li>
          <i aria-hidden="true"><svg viewBox="0 0 24 24" width="20" height="20"><path d="M7.5 4.6v14.8a.8.8 0 0 0 1.22.68l12-7.4a.8.8 0 0 0 0-1.36l-12-7.4a.8.8 0 0 0-1.22.68z" fill="currentColor" /></svg></i>
          <div><b>Listen</b><span>Press <b class="in">Play</b> at the top right. The player opens at the bottom with speed, volume and repeat.</span></div>
          <p class="keys"><kbd>Space</kbd></p>
        </li>
        <li>
          <i aria-hidden="true"><svg viewBox="0 0 20 20" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M7 3.5v8.5m0-8.5a1.2 1.2 0 0 1 2.4 0V10m0-5.5a1.2 1.2 0 0 1 2.4 0V10m0-3.5a1.2 1.2 0 0 1 2.4 0v5.2c0 3-2 4.8-4.4 4.8-2 0-3-1-4.2-2.7L3.8 11.2a1.2 1.2 0 0 1 2-1.3L7 11" /></svg></i>
          <div><b>Click a word</b><span>Click to hear it. Right-click a word or a verse for its meaning, bookmark and more.</span></div>
        </li>
        <li>
          <i aria-hidden="true"><svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M12 4v11M7 10.5l5 5 5-5M5 20h14" /></svg></i>
          <div><b>Keep content for later</b><span>Download a surah from the player, or save audio and tafsir for offline use in the <b class="in">Offline manager</b> in Settings.</span></div>
        </li>
        <li>
          <i aria-hidden="true"><svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3" /><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z" /></svg></i>
          <div><b>Change anything later</b><span>Settings is the gear at the top right. Everything you chose here is in it, and you can search it.</span></div>
          <p class="keys"><kbd>,</kbd></p>
        </li>
      </ul>
    {/if}

    <footer>
      {#if step > 0}<button class="ghost" onclick={() => go(step - 1)}>Back</button>{:else}<span></span>{/if}
      {#if step < STEPS.length - 1}
        <button class="pri" onclick={() => go(step + 1)}>Next</button>
      {:else}
        <button class="pri" onclick={finish}>Start reading</button>
      {/if}
    </footer>
  </div>
</div>

<style>
  .scrim { position: fixed; inset: 0; z-index: 95; display: grid; place-items: center; background: color-mix(in oklab, var(--bg) 60%, transparent); backdrop-filter: blur(6px); animation: fade 0.25s; }
  @keyframes fade { from { opacity: 0; } }
  .card {
    width: min(1080px, calc((100vw - 32px) / var(--zoom, 1))); max-height: calc((100vh - 32px) / var(--zoom, 1)); overflow: auto;
    min-height: min(720px, calc((100vh - 32px) / var(--zoom, 1))); display: flex; flex-direction: column;
    padding: 24px 32px 24px; border-radius: var(--r-lg); background: var(--chrome); border: 1px solid var(--hair);
    box-shadow: var(--e3); animation: pop 0.3s var(--ease);
  }
  @keyframes pop { from { opacity: 0; transform: translateY(10px) scale(0.985); } }
  header { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 18px; }
  ol { display: flex; gap: 14px; list-style: none; padding: 0; margin: 0; font-size: var(--t-meta); color: var(--ink-dim); }
  ol li { display: flex; align-items: center; gap: 6px; }
  ol li span { display: grid; place-items: center; width: 20px; height: 20px; border-radius: var(--r-pill); border: 1px solid var(--hair-2); font-size: var(--t-meta); font-variant-numeric: tabular-nums; }
  ol li.on { color: var(--ink); font-weight: 600; }
  ol li.on span, ol li.done span { background: var(--accent); border-color: var(--accent); color: var(--accent-ink); }
  ol li.on span { box-shadow: 0 0 0 3px var(--accent-soft); }
  ol li:not(.on):not(.done) { opacity: 0.7; }
  .skip { color: var(--muted); font-size: var(--t-meta); height: 32px; padding: 0 14px; border-radius: var(--r-md); background: transparent; }
  .skip:hover { background: var(--ink-6); color: var(--ink); }
  h2 { font-size: var(--t-title); font-weight: 600; letter-spacing: -0.01em; }
  .sub { margin-top: 6px; color: var(--muted); font-size: var(--t-body); line-height: 1.55; }
  h3 { margin: 20px 0 8px; font-size: var(--t-meta); letter-spacing: 0.08em; text-transform: uppercase; color: var(--ink-dim); font-weight: 600; }
  .themes { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; margin-top: 12px; }
  .row.auto { margin-top: 16px; }
  .th { display: flex; flex-direction: column; gap: 8px; padding: 9px; border-radius: var(--r-lg); text-align: left; background: var(--btn); }
  .th b { font-size: var(--t-meta); font-weight: 400; color: var(--muted); padding: 0 2px; }
  .sw { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 8px; height: 88px; padding: 0 8px; border-radius: var(--r-md); overflow: hidden; box-shadow: inset 0 0 0 1px color-mix(in oklab, var(--ink) 18%, transparent); }
  .sw .ink { font-family: 'Amiri Quran', serif; font-size: 20px; line-height: 1.5; white-space: nowrap; direction: rtl; }
  .sw i { width: 34px; height: 5px; border-radius: var(--r-sm); }
  .th:hover, .chip:hover, .sc:hover, .mode:hover { background: var(--btn-hover); }
  .on:not(li) { background: var(--on-bg) !important; box-shadow: var(--on-ring); }
  .on:not(li) b { color: var(--on-fg); font-weight: 650; }
  .row { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip { padding: 9px 18px; border-radius: var(--r-md); border: 1px solid var(--hair); background: var(--ink-6); font-size: var(--t-body); font-weight: 500; transition: background-color 0.15s, border-color 0.15s; }
  .chip:hover { background: var(--btn-hover); }
  .modes { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 16px; }
  .mode { display: flex; flex-direction: column; gap: 4px; align-items: flex-start; text-align: left; padding: 12px 16px; border-radius: var(--r-md); background: var(--btn); }
  .mode b { font-size: var(--t-sub); }
  .mode span { color: var(--ink-dim); font-size: var(--t-meta); line-height: 1.4; }
  .scripts { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
  .sc { display: flex; flex-direction: column; align-items: center; gap: 3px; padding: 10px 8px 10px; border-radius: var(--r-lg); background: var(--btn); text-align: center; min-width: 0; }
  .sc .ar { font-size: 20px; line-height: 1.7; color: var(--ink); max-width: 100%; min-height: 2.8em; display: flex; align-items: center; justify-content: center; text-wrap: balance; }
  .sc b { font-size: var(--t-body); font-weight: 600; margin-top: 2px; }
  .sc small { color: var(--ink-dim); font-size: var(--t-meta); line-height: 1.4; }
  .sc :global([class^='tj-']) { color: inherit; }
  .sc :global(.tj-ham_wasl), .sc :global(.tj-laam_shamsiyah) { color: var(--ink-faint); }
  .sc :global(.tj-madda_normal) { color: #e0803a; }
  .sc :global(.tj-madda_permissible) { color: #e0a23a; }
  .duo { display: grid; grid-template-columns: minmax(0, 5fr) minmax(0, 7fr); gap: 16px; margin-top: 8px; }
  .duo h3 { margin: 12px 0 8px; }
  .find { display: flex; align-items: center; gap: 8px; height: 38px; padding: 0 12px; border-radius: var(--r-md); background: var(--btn); border: 1px solid var(--btn-line); color: var(--ink-dim); transition: border-color 0.15s, box-shadow 0.15s; }
  .find:focus-within { background: var(--btn-hover); box-shadow: 0 0 0 3px var(--accent-soft); }
  .find input { flex: 1; min-width: 0; background: none; border: 0; outline: 0; color: var(--ink); font: inherit; font-size: var(--t-body); user-select: text; -webkit-user-select: text; }
  .list { margin-top: 8px; height: 276px; overflow-y: auto; display: flex; flex-direction: column; gap: 2px; padding: 4px; border-radius: var(--r-lg); background: color-mix(in oklab, var(--ink) 4%, transparent); border: 1px solid var(--hair); }
  .duo section:last-child .list { margin-top: 0; height: 322px; }
  .lang { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 0 14px; min-height: 48px; border-radius: var(--r-md); text-align: left; font-size: var(--t-body); border: 1px solid transparent; transition: background-color 0.15s, border-color 0.15s; flex: none; }
  .lang small { color: var(--ink-dim); font-size: var(--t-meta); font-variant-numeric: tabular-nums; }
  .lang:hover { background: var(--btn); }
  .lang.on { background: var(--on-bg); color: var(--on-fg); font-weight: 600; box-shadow: var(--on-bar); }
  .lang.on small { color: inherit; }
  .opt { display: flex; align-items: center; gap: 12px; padding: 0 14px; min-height: 48px; border-radius: var(--r-md); text-align: left; border: 1px solid transparent; transition: background-color 0.15s, border-color 0.15s; flex: none; }
  .opt:hover { background: var(--btn); }
  .who { display: flex; flex-direction: column; gap: 2px; flex: 1; min-width: 0; }
  .who b { font-size: var(--t-body); font-weight: 600; }
  .who small { font-size: var(--t-meta); color: var(--ink-dim); }
  .dot { flex: none; width: 18px; height: 18px; border-radius: 50%; border: 2px solid var(--btn-line); display: grid; place-items: center; transition: border-color 0.15s; }
  .opt.on { background: var(--on-bg); box-shadow: var(--on-bar); }
  .opt.on .dot { border-color: var(--on-fg); }
  .opt.on .dot::after { content: ''; width: 8px; height: 8px; border-radius: 50%; background: var(--on-fg); animation: dot 0.25s var(--ease); }
  @keyframes dot { from { transform: scale(0); } }
  .empty { padding: 20px 14px; text-align: center; color: var(--ink-dim); font-size: var(--t-body); line-height: 1.5; }
  .note { margin-top: 16px; padding: 12px 14px; border-radius: var(--r-md); background: var(--accent-soft); font-size: var(--t-body); line-height: 1.55; }
  .ready { display: flex; align-items: center; gap: 18px; }
  .tick { flex: none; width: 58px; height: 58px; border-radius: 50%; display: grid; place-items: center; background: var(--accent); color: var(--accent-ink); box-shadow: 0 0 0 7px var(--accent-soft); animation: dot 0.4s var(--ease); }
  .guide { list-style: none; margin: 24px 0 0; padding: 0; display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .guide li { position: relative; display: flex; align-items: flex-start; gap: 14px; padding: 16px 18px; border-radius: var(--r-lg); background: var(--btn); border: 1px solid var(--line); transition: background-color 0.15s, border-color 0.15s; }
  .guide li:hover { background: var(--btn-hover); border-color: var(--btn-line); }
  .guide i { flex: none; width: 44px; height: 44px; border-radius: var(--r-lg); display: grid; place-items: center; background: var(--accent-soft); color: var(--accent); }
  .guide div { display: flex; flex-direction: column; gap: 4px; min-width: 0; flex: 1; }
  .guide div > b { font-size: var(--t-sub); font-weight: 600; }
  .guide span { color: var(--ink-dim); font-size: var(--t-body); line-height: 1.55; }
  .guide span .in { color: var(--ink); font-size: inherit; font-weight: 600; }
  .keys { flex: none; margin: 0; display: flex; gap: 4px; }
  kbd { display: inline-block; min-width: 22px; padding: 1px 7px 2px; border-radius: var(--r-sm); border: 1px solid var(--btn-line); border-bottom-width: 2px; background: var(--bg); color: var(--ink); font: inherit; font-size: var(--t-meta); font-weight: 600; text-align: center; line-height: 1.5; }
  footer { display: flex; justify-content: space-between; align-items: center; margin-top: auto; padding-top: 16px; position: sticky; bottom: -24px; padding-bottom: 24px; margin-bottom: -24px; background: linear-gradient(transparent, var(--chrome) 18px); }
  .ghost { height: 32px; padding: 0 14px; border-radius: var(--r-md); color: var(--ink); background: var(--ink-6); font-size: var(--t-body); font-weight: 600; }
  .ghost:hover { background: var(--btn-hover); }
  .pri { height: 32px; padding: 0 18px; border-radius: var(--r-md); background: var(--accent); color: var(--accent-ink); font-size: var(--t-body); font-weight: 600; box-shadow: var(--e1); }
  .pri:hover { opacity: 0.92; }
  button:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
  @media (max-width: 1000px) { .themes { grid-template-columns: repeat(3, 1fr); } }
  @media (max-width: 760px) { .guide { grid-template-columns: 1fr; } .ready { flex-direction: column; align-items: flex-start; } .duo { grid-template-columns: 1fr; } .themes { grid-template-columns: repeat(2, 1fr); } .scripts { grid-template-columns: repeat(2, 1fr); } .modes { grid-template-columns: 1fr; } }
</style>
