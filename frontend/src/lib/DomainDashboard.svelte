<script>
  import Icon from './Icon.svelte';

  export let domain = null;
  export let loading = false;
  export let err = '';
  export let busy = '';
  export let onRestart = () => {};
  export let onRefresh = () => {};
  export let onGoTab = () => {};

  let showAllLogs = false;
  let copiedId = false;
  let copyTimer = null;

  $: connected = !!(domain && domain.connected);
  $: dotClass = domain ? (domain.status === 'running' ? 'running' : domain.status === 'starting' || domain.status === 'restarting' ? 'restarting' : domain.status === 'crashed' ? 'crashed' : 'stopped') : 'stopped';
  $: statusLabel = !domain ? 'Stopped' : domain.status === 'running' ? 'Running' : domain.status === 'stopped' ? 'Stopped' : domain.status === 'crashed' ? 'Error' : domain.status === 'starting' ? 'Memulai' : domain.status === 'restarting' ? 'Restarting' : domain.status;
  $: logs = (domain && domain.logs) || [];
  $: shownLogs = showAllLogs ? logs : logs.slice(-5);
  $: extraCount = (domain && domain.extraDomains && domain.extraDomains.length) || 0;
  $: customCount = (domain && domain.customHostnames && domain.customHostnames.length) || 0;
  $: totalRoutes = connected ? 1 + extraCount + customCount : 0;

  function shortId(id) {
    if (!id) return '';
    return id.length > 14 ? id.slice(0, 8) + '...' + id.slice(-4) : id;
  }

  async function salinId() {
    if (!domain || !domain.tunnelId) return;
    try { await navigator.clipboard.writeText(domain.tunnelId); } catch {}
    copiedId = true;
    clearTimeout(copyTimer);
    copyTimer = setTimeout(() => copiedId = false, 1500);
  }

  // Klasifikasi level log dari isi baris (cloudflared tidak mengirim level terstruktur).
  function logLevel(line) {
    const l = String(line || '').toLowerCase();
    if (/(error|failed|failure|fatal|panic)/.test(l)) return 'err';
    if (/warn/.test(l)) return 'warn';
    return '';
  }
</script>

<div class="row1">
  <h3>Dashboard Domain</h3>
  <span class="pill"><span class="dot {dotClass}"></span>{statusLabel}</span>
</div>
{#if err && domain}<p class="err">{err}</p>{/if}

{#if loading}
  <div class="card" style="margin-top:12px"><p class="muted2">Memuat status domain...</p></div>
{:else if err && !domain}
  <div class="card" style="margin-top:12px">
    <p class="err">{err}</p>
    <button class="btn small" style="margin-top:10px" on:click={onRefresh}><Icon name="refresh" size={14} /> Coba Lagi</button>
  </div>
{:else if connected}
  <div class="card" style="margin-top:12px">
    <b class="hostname">{domain.hostname}</b>
    <div class="kv">
      <div><span class="k">Status koneksi</span><span class="v">Terhubung</span></div>
      {#if domain.tunnelName}<div><span class="k">Tunnel</span><span class="v">{domain.tunnelName}</span></div>{/if}
      {#if domain.tunnelId}
        <div>
          <span class="k">Tunnel ID</span>
          <span class="v"><code>{shortId(domain.tunnelId)}</code> <button class="linkbtn" on:click={salinId}>{copiedId ? 'Tersalin' : 'Salin'}</button></span>
        </div>
      {/if}
    </div>
    <div class="rowbtn" style="margin-top:14px">
      <button class="btn small" disabled={busy !== ''} on:click={onRestart}><Icon name="refresh" size={14} /> {busy === 'restart' ? 'Memproses...' : 'Restart Tunnel'}</button>
      <button class="btn small" on:click={() => onGoTab('cloudflare')}><Icon name="edit" size={14} /> Kelola</button>
    </div>
  </div>

  <div class="card" style="margin-top:12px">
    <div class="stats">
      <div class="stat"><span class="sv">{statusLabel}</span><span class="sk">Status Tunnel</span></div>
      <div class="stat"><span class="sv">{extraCount}</span><span class="sk">Domain Tambahan</span></div>
      <div class="stat"><span class="sv">{customCount}</span><span class="sk">Custom Hostname</span></div>
      <div class="stat"><span class="sv">{totalRoutes}</span><span class="sk">Total Routing</span></div>
    </div>
  </div>
{:else}
  <div class="card" style="margin-top:12px">
    <p class="muted2" style="margin-top:0">Belum ada domain yang terhubung ke Cloudflare Tunnel.</p>
    <button class="btn small primary" style="margin-top:12px" on:click={() => onGoTab('cloudflare')}>Hubungkan Cloudflare</button>
  </div>
{/if}

<div class="card" style="margin-top:12px">
  <div class="row1">
    <h3>Log Tunnel</h3>
    <div class="rowbtn">
      <button class="btn small" disabled={busy !== ''} on:click={onRefresh}><Icon name="refresh" size={14} /> Refresh Log</button>
      {#if logs.length > 5}
        <button class="btn small" on:click={() => showAllLogs = !showAllLogs}>{showAllLogs ? 'Tutup' : 'Lihat Semua Log'}</button>
      {/if}
    </div>
  </div>
  {#if logs.length}
    <div class="logbox" class:expanded={showAllLogs}>
      {#each shownLogs as line}
        <div class="logline {logLevel(line)}">{line}</div>
      {/each}
    </div>
    {#if !showAllLogs && logs.length > 5}
      <p class="muted2">Menampilkan 5 baris terbaru dari {logs.length} baris.</p>
    {/if}
  {:else}
    <p class="muted2">Belum ada log.</p>
  {/if}
</div>

<style>
  h3{margin:0;font-size:16px}
  .muted2{color:var(--muted);font-size:13px;margin:8px 0 0}
  .row1{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
  .hostname{font-size:19px;letter-spacing:-.02em;word-break:break-all}
  .rowbtn{display:flex;gap:8px;flex-wrap:wrap}
  .err{color:#FF3B30;font-size:13px;margin:10px 0 0}
  .kv{margin-top:12px;display:flex;flex-direction:column;gap:8px}
  .kv > div{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;font-size:14px}
  .kv .k{color:var(--muted)}
  .kv .v{word-break:break-all;text-align:right}
  .linkbtn{border:none;background:none;color:var(--text);font-size:13px;font-weight:600;padding:2px 4px;text-decoration:underline}
  .stats{display:flex;flex-wrap:wrap;gap:8px}
  .stat{flex:1 1 120px;display:flex;flex-direction:column;gap:2px;background:var(--card2);border:1px solid var(--border);border-radius:12px;padding:10px 12px}
  .sv{font-size:17px;font-weight:700;letter-spacing:-.01em}
  .sk{font-size:12px;color:var(--muted)}
  .logbox{margin-top:12px;background:#111;border:1px solid var(--border);border-radius:14px;padding:12px 14px;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:12.5px;line-height:1.7;overflow:auto;color:#EDEDED;max-height:190px}
  .logbox.expanded{max-height:400px}
  .logline{white-space:pre-wrap;word-break:break-word}
  .logline.warn{color:#FFB340}
  .logline.err{color:#FF7A72}
</style>
