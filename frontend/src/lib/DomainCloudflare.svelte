<script>
  import Icon from './Icon.svelte';
  import DotMenu from './DotMenu.svelte';

  export let domain = null;
  export let loading = false;
  export let err = '';
  export let busy = '';
  export let onConnect = async () => ({ ok: false, error: '' });
  export let onSetup = async () => ({ ok: false, error: '' });
  export let onRestart = async () => ({});
  export let onDisconnect = async () => ({});
  export let onExtraAdd = async () => ({ ok: false, error: '' });
  export let onExtraDelete = async () => ({});
  export let onLoadZones = async () => ({ ok: false, error: '' });

  let apiToken = '', zones = [], zoneId = '', subdomain = '';
  let showSetup = false, showConnect = false, localErr = '';
  let extraZones = [], extraZoneId = '', extraSubdomain = '', extraPort = '';
  let showTambah = false, errExtra = '', searchExtra = '';
  let copiedId = false, copyTimer = null;

  $: connected = !!(domain && domain.connected);
  $: dotClass = domain ? (domain.status === 'running' ? 'running' : domain.status === 'starting' || domain.status === 'restarting' ? 'restarting' : domain.status === 'crashed' ? 'crashed' : 'stopped') : 'stopped';
  $: extras = (domain && domain.extraDomains) || [];
  $: filteredExtras = (() => {
    const q = searchExtra.trim().toLowerCase();
    if (!q) return extras;
    return extras.filter((d) => (d.hostname || '').toLowerCase().includes(q));
  })();
  $: previewHostname = (() => {
    const sub = extraSubdomain.trim().toLowerCase();
    const z = extraZones.find((x) => x.id === extraZoneId);
    if (!sub || !z || !validSubdomain(sub)) return '';
    return sub + '.' + z.name;
  })();

  function validSubdomain(s) { return /^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$/.test(s); }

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

  async function salinTeks(teks) {
    try { await navigator.clipboard.writeText(teks); } catch {}
  }

  async function connect() {
    if (!apiToken.trim()) { localErr = 'API token wajib diisi.'; return; }
    localErr = '';
    const r = await onConnect(apiToken.trim());
    if (!r.ok) { localErr = r.error || 'gagal hubungkan Cloudflare'; return; }
    zones = r.zones || [];
    zoneId = zones.length ? zones[0].id : '';
    showSetup = true; showConnect = false;
  }

  async function setup() {
    localErr = '';
    const r = await onSetup(zoneId, subdomain.trim().toLowerCase());
    if (!r.ok) { localErr = r.error || 'gagal pasang domain'; return; }
    showSetup = false; showConnect = false; subdomain = ''; apiToken = '';
  }

  async function putuskan() {
    const host = domain && domain.hostname ? domain.hostname : 'domain ini';
    if (!window.confirm('Putuskan domain ' + host + '? Tunnel + DNS akan dihapus dari Cloudflare.')) return;
    const r = await onDisconnect();
    if (r && !r.ok && r.error) localErr = r.error;
    else { showSetup = false; showConnect = false; subdomain = ''; apiToken = ''; }
  }

  function startChange() { showConnect = true; showSetup = false; localErr = ''; }

  async function mulaiTambah() {
    errExtra = ''; showTambah = true;
    if (!extraZones.length) {
      const r = await onLoadZones();
      if (!r.ok) { errExtra = r.error || 'gagal ambil zones'; return; }
      extraZones = r.zones || [];
      extraZoneId = extraZones.length ? extraZones[0].id : '';
    }
  }

  async function tambahExtra() {
    const r = await onExtraAdd({ zoneId: extraZoneId, subdomain: extraSubdomain.trim().toLowerCase(), port: parseInt(extraPort, 10) });
    if (!r.ok) { errExtra = r.error || 'gagal tambah domain'; return; }
    showTambah = false; extraSubdomain = ''; extraPort = '';
  }

  async function hapusExtra(hostname) {
    if (!window.confirm('Hapus domain ' + hostname + '? DNS dan aturan tunnel di Cloudflare ikut dihapus.')) return;
    await onExtraDelete(hostname);
  }
</script>

<div class="card">
  {#if loading}
    <p class="muted2" style="margin-top:0">Memuat status domain...</p>
  {:else if connected}
    <div class="row1"><b class="hostname">{domain.hostname}</b><span class="pill"><span class="dot {dotClass}"></span>{domain.status}</span></div>
    {#if domain.tunnelId}
      <p class="muted2">Tunnel: <code>{shortId(domain.tunnelId)}</code>
        <button class="linkbtn" on:click={salinId}>{copiedId ? 'Tersalin' : 'Salin ID'}</button>{#if domain.tunnelName} · {domain.tunnelName}{/if}
      </p>
    {:else if domain.tunnelName}
      <p class="muted2">Tunnel: {domain.tunnelName}</p>
    {/if}
    <div class="rowbtn" style="margin-top:14px">
      <button class="btn small" disabled={busy !== ''} on:click={onRestart}><Icon name="refresh" size={14} /> {busy === 'restart' ? 'Memproses...' : 'Restart Tunnel'}</button>
      <button class="btn small" disabled={busy !== ''} on:click={startChange}><Icon name="edit" size={14} /> Ganti Domain</button>
      <button class="btn small danger" disabled={busy !== ''} on:click={putuskan}><Icon name="close" size={14} /> {busy === 'disconnect' ? 'Memproses...' : 'Putuskan'}</button>
    </div>
    {#if showConnect}
      <p class="muted2" style="margin-top:16px">Paste ulang API token untuk ganti domain.</p>
      <label class="lbl">API Token Cloudflare</label>
      <input type="password" placeholder="Paste API token Cloudflare" bind:value={apiToken} />
      <p class="muted2">Izin yang dibutuhkan: Tunnel Edit, DNS Edit, Zone Read, Account Read, SSL and Certificates Edit (untuk menu Ingress). <a href="https://dash.cloudflare.com/profile/api-tokens" target="_blank" rel="noreferrer">Buat token di dashboard Cloudflare</a></p>
      {#if localErr}<p class="err">{localErr}</p>{/if}
      <button class="btn primary" style="margin-top:10px" disabled={busy !== ''} on:click={connect}>{busy === 'connect' ? 'Memproses...' : 'Hubungkan'}</button>
    {/if}
    {#if showSetup}
      <label class="lbl" style="margin-top:16px">Zone</label>
      <select bind:value={zoneId}>
        {#each zones as z}<option value={z.id}>{z.name}</option>{/each}
      </select>
      <label class="lbl">Subdomain</label>
      <input placeholder="contoh: srv9" bind:value={subdomain} />
      {#if localErr}<p class="err">{localErr}</p>{/if}
      <button class="btn primary" style="margin-top:10px" disabled={busy !== ''} on:click={setup}>{busy === 'setup' ? 'Memproses...' : 'Pasang Domain'}</button>
    {/if}
    {#if !showConnect && !showSetup && err}<p class="err">{err}</p>{/if}
    {#if !showConnect && !showSetup && localErr}<p class="err">{localErr}</p>{/if}
  {:else}
    <h3>Hubungkan Cloudflare</h3>
    <p class="muted2">Belum ada domain. Pasang domain utama lewat Cloudflare Tunnel.</p>
    {#if !showSetup}
      <label class="lbl">API Token Cloudflare</label>
      <input type="password" placeholder="Paste API token Cloudflare" bind:value={apiToken} />
      <p class="muted2">Izin yang dibutuhkan: Tunnel Edit, DNS Edit, Zone Read, Account Read, SSL and Certificates Edit (untuk menu Ingress). <a href="https://dash.cloudflare.com/profile/api-tokens" target="_blank" rel="noreferrer">Buat token di dashboard Cloudflare</a></p>
      {#if localErr}<p class="err">{localErr}</p>{/if}
      <button class="btn primary" style="margin-top:10px" disabled={busy !== ''} on:click={connect}>{busy === 'connect' ? 'Memproses...' : 'Hubungkan'}</button>
    {/if}
    {#if showSetup}
      <label class="lbl" style="margin-top:16px">Zone</label>
      <select bind:value={zoneId}>
        {#each zones as z}<option value={z.id}>{z.name}</option>{/each}
      </select>
      <label class="lbl">Subdomain</label>
      <input placeholder="contoh: srv9" bind:value={subdomain} />
      {#if localErr}<p class="err">{localErr}</p>{/if}
      <button class="btn primary" style="margin-top:10px" disabled={busy !== ''} on:click={setup}>{busy === 'setup' ? 'Memproses...' : 'Pasang Domain'}</button>
    {/if}
    {#if err}<p class="err">{err}</p>{/if}
  {/if}
</div>

<div class="card" style="margin-top:12px">
  <div class="row1"><h3>Domain Tambahan</h3><span class="muted2" style="margin-top:0">{extras.length} domain</span></div>
  <p class="muted2">Domain ekstra lewat tunnel yang sama, masing-masing ke port internal sendiri. Contoh: satu domain buat tiap app.</p>
  {#if loading}
    <p class="muted2">Memuat domain tambahan...</p>
  {:else if err && !domain}
    <p class="err">{err}</p>
  {:else}
    <div class="searchrow">
      <Icon name="search" size={16} />
      <input class="searchinput" placeholder="Cari domain..." bind:value={searchExtra} />
    </div>
    {#if filteredExtras.length}
      <div class="extralist">
        {#each filteredExtras as ex}
          <div class="extrarow">
            <div class="extrahost"><b>{ex.hostname}</b><span class="muted2"> → port {ex.port}</span></div>
            <DotMenu disabled={busy !== ''} items={[
              { label: 'Salin domain', icon: 'file', onSelect: () => salinTeks(ex.hostname) },
              { label: 'Hapus domain', icon: 'trash', danger: true, onSelect: () => hapusExtra(ex.hostname) },
            ]} />
          </div>
        {/each}
      </div>
    {:else if searchExtra.trim()}
      <p class="muted2">Tidak ada domain yang cocok dengan pencarian.</p>
    {:else}
      <p class="muted2">Belum ada domain tambahan.</p>
    {/if}
  {/if}
  {#if !showTambah}
    <button class="btn small" style="margin-top:12px" disabled={busy !== '' || !connected} on:click={mulaiTambah}><Icon name="plus" size={14} /> Tambah Domain</button>
  {:else}
    <label class="lbl">Zone</label>
    <select bind:value={extraZoneId}>
      {#each extraZones as z}<option value={z.id}>{z.name}</option>{/each}
    </select>
    <label class="lbl">Subdomain</label>
    <input placeholder="contoh: bot" bind:value={extraSubdomain} />
    {#if previewHostname}
      <p class="preview">Jadinya: <b>{previewHostname}</b></p>
    {/if}
    <label class="lbl">Port Internal</label>
    <input type="number" placeholder="contoh: 3101" bind:value={extraPort} min="1" max="65535" />
    {#if errExtra}<p class="err">{errExtra}</p>{/if}
    <div class="rowbtn" style="margin-top:10px">
      <button class="btn primary small" disabled={busy !== ''} on:click={tambahExtra}>{busy === 'extraAdd' ? 'Memproses...' : 'Tambah'}</button>
      <button class="btn small" disabled={busy !== ''} on:click={() => { showTambah = false; errExtra = ''; }}>Batal</button>
    </div>
  {/if}
</div>

<style>
  h3{margin:0;font-size:16px}
  .muted2{color:var(--muted);font-size:13px;margin:8px 0 0}
  .row1{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
  .hostname{font-size:19px;letter-spacing:-.02em;word-break:break-all}
  .rowbtn{display:flex;gap:8px;flex-wrap:wrap}
  .lbl{display:block;font-size:13px;font-weight:600;margin:14px 0 6px}
  .err{color:#FF3B30;font-size:13px;margin:10px 0 0}
  .linkbtn{border:none;background:none;color:var(--text);font-size:13px;font-weight:600;padding:2px 4px;text-decoration:underline}
  .btn.danger{color:#FF3B30}
  .searchrow{display:flex;align-items:center;gap:8px;margin-top:12px}
  .searchrow .searchinput{flex:1}
  .extralist{margin-top:12px;display:flex;flex-direction:column;gap:8px}
  .extrarow{display:flex;align-items:center;justify-content:space-between;gap:10px;background:rgba(255,255,255,.04);border:1px solid var(--border);border-radius:12px;padding:10px 12px}
  .extrahost{font-size:14px;word-break:break-all;min-width:0}
  .extrahost .muted2{margin-left:6px}
  .preview{margin:10px 0 0;font-size:14px;color:var(--muted)}
  .preview b{color:var(--text)}
</style>
