<script>
  import Icon from './Icon.svelte';
  import DotMenu from './DotMenu.svelte';

  export let domain = null;
  export let loading = false;
  export let err = '';
  export let busy = '';
  export let ingress = null;
  export let ingressErr = '';
  export let onConnect = async () => ({ ok: false, error: '' });
  export let onSetup = async () => ({ ok: false, error: '' });
  export let onRestart = async () => ({});
  export let onDisconnect = async () => ({});
  export let onExtraAdd = async () => ({ ok: false, error: '' });
  export let onExtraDelete = async () => ({});
  export let onExtraPort = async () => ({ ok: false, error: '' });
  export let onIngressPort = async () => ({ ok: false, error: '' });
  export let onRefreshIngress = async () => {};
  export let onLoadZones = async () => ({ ok: false, error: '' });

  let apiToken = '', zones = [], zoneId = '', subdomain = '';
  let showSetup = false, showConnect = false, localErr = '';
  let extraZones = [], extraZoneId = '', extraSubdomain = '', extraPort = '';
  let showTambah = false, errExtra = '', searchExtra = '';
  let filterJenis = 'semua'; // 'semua' | 'utama' | 'tambahan' | 'custom'
  let copiedId = false, copyTimer = null;
  let editingHost = '', editPort = '', editErr = '', warnHost = '', warnText = '';

  $: connected = !!(domain && domain.connected);
  $: dotClass = domain ? (domain.status === 'running' ? 'running' : domain.status === 'starting' || domain.status === 'restarting' ? 'restarting' : domain.status === 'crashed' ? 'crashed' : 'stopped') : 'stopped';
  $: tunnelLive = domain && domain.status === 'running';
  $: tunnelTarget = domain && domain.tunnelId ? domain.tunnelId + '.cfargotunnel.com' : '';
  $: rules = (ingress && ingress.rules) || [];
  $: saasZones = (ingress && ingress.saasZones) || [];
  $: filteredRules = (() => {
    const q = searchExtra.trim().toLowerCase();
    return rules.filter((r) => {
      if (filterJenis !== 'semua') {
        const j = r.source === 'utama' ? 'utama' : r.source === 'custom' ? 'custom' : 'tambahan';
        if (j !== filterJenis) return false;
      }
      return !q || (r.hostname || '').toLowerCase().includes(q);
    });
  })();
  $: filtering = filterJenis !== 'semua' || searchExtra.trim() !== '';

  // Fokus + seleksi isi input port begitu muncul (biar langsung ketik, tanpa tap lagi).
  function focusInput(node) { node.focus(); node.select(); }
  $: previewHostname = (() => {
    const sub = extraSubdomain.trim().toLowerCase();
    const z = extraZones.find((x) => x.id === extraZoneId);
    if (!sub || !z || !validSubdomain(sub)) return '';
    return sub + '.' + z.name;
  })();

  function validSubdomain(s) { return /^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$/.test(s); }

  // Label DNS per baris: tambahan + utama CNAME ke tunnel, custom CNAME ke fallback origin zone SaaS-nya.
  function dnsLabel(rule) {
    if (rule.source === 'custom') {
      const z = saasZones.find((x) => x.zoneId === rule.zoneId) || saasZones[0];
      return z && z.fallbackOrigin ? 'CNAME → ' + z.fallbackOrigin : 'CNAME → fallback SaaS';
    }
    return tunnelTarget ? 'CNAME → ' + tunnelTarget : 'CNAME → tunnel';
  }

  function jenisLabel(source) { return source === 'utama' ? 'Utama' : source === 'custom' ? 'Custom' : 'Tambahan'; }

  // Badge status dari hasil backend: active hijau, pending kuning, gagal merah, sisanya netral.
  function statusBadge(status) {
    const s = String(status || '').toLowerCase();
    if (s === 'active') return { label: 'Active', cls: 'ok' };
    if (s.startsWith('pending') || s === 'initializing') return { label: 'Pending', cls: 'warn' };
    if (s === 'failed' || s === 'error') return { label: 'Error', cls: 'bad' };
    if (!s || s === 'unknown') return { label: 'Unknown', cls: 'mute' };
    return { label: status, cls: 'mute' };
  }

  function menuItems(rule) {
    const items = [{ label: 'Salin domain', icon: 'file', onSelect: () => salinTeks(rule.hostname) }];
    if (rule.kind === 'extra' || (!rule.kind && rule.source === 'tambahan')) items.push({ label: 'Hapus domain', icon: 'trash', danger: true, onSelect: () => hapusExtra(rule.hostname) });
    return items;
  }

  function mulaiEdit(rule) {
    if ((rule.kind ? rule.kind === 'main' : rule.source === 'utama') || busy !== '') return;
    editingHost = rule.hostname; editPort = String(rule.port); editErr = '';
  }

  function batalEdit() { editingHost = ''; editErr = ''; }

  async function simpanEdit(rule) {
    if (editingHost !== rule.hostname) return; // sudah disimpan/dibatalkan (Enter lalu blur)
    const port = parseInt(editPort, 10);
    if (!Number.isInteger(port) || port < 1 || port > 65535) { editErr = 'Port harus angka 1-65535.'; return; }
    if (port === rule.port) { batalEdit(); return; }
    const fn = rule.source === 'custom' ? onIngressPort : onExtraPort;
    const r = await fn({ hostname: rule.hostname, port });
    if (!r.ok) { editErr = r.error || 'gagal ubah port'; return; }
    warnHost = r.warning ? rule.hostname : ''; warnText = r.warning || '';
    editingHost = ''; editErr = '';
  }

  function editKey(e, rule) {
    if (e.key === 'Enter') simpanEdit(rule);
    else if (e.key === 'Escape') batalEdit();
  }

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
  <div class="row1"><h3>Semua Domain</h3><span class="muted2" style="margin-top:0">{rules.length} domain</span></div>
  <p class="muted2">Domain utama, tambahan, dan custom hostname lewat tunnel yang sama. Klik port buat mengubahnya — DNS tidak ikut berubah.</p>
  {#if loading}
    <p class="muted2">Memuat domain...</p>
  {:else if ingressErr && !ingress}
    <p class="err">{ingressErr}</p>
    <button class="btn small" style="margin-top:10px" on:click={onRefreshIngress}>Coba Lagi</button>
  {:else}
    <div class="searchrow">
      <Icon name="search" size={16} />
      <input class="searchinput" placeholder="Cari domain..." bind:value={searchExtra} />
    </div>
    <div class="filterrow">
      {#each [['semua', 'Semua'], ['utama', 'Utama'], ['tambahan', 'Tambahan'], ['custom', 'Custom']] as [id, label]}
        <button class="chip" class:active={filterJenis === id} on:click={() => (filterJenis = id)}>{label}</button>
      {/each}
      {#if filtering}<span class="muted2">{filteredRules.length} dari {rules.length}</span>{/if}
    </div>
    {#if filteredRules.length}
      <div class="extralist">
        {#each filteredRules as rule}
          <div class="extrarow">
            <div class="extrahost">
              <div class="hostline">
                <b>{rule.hostname}</b>
                <span class="tag">{jenisLabel(rule.source)}</span>
                {#if rule.source === 'custom'}
                  {@const badge = statusBadge(rule.status)}
                  <span class="statusbadge {badge.cls}">{badge.label}</span>
                {:else}
                  <span class="statusbadge {tunnelLive ? 'ok' : 'mute'}">{tunnelLive ? 'Aktif' : (domain.status || 'Unknown')}</span>
                {/if}
              </div>
              <div class="subline muted2">{dnsLabel(rule)}{#if rule.zoneName} · {rule.zoneName}{/if}{#if rule.source === 'custom' && rule.sslStatus} · sertifikat {rule.sslStatus}{/if}</div>
              {#if editingHost === rule.hostname && editErr}<div class="errline">{editErr}</div>{/if}
              {#if warnHost === rule.hostname && warnText}<div class="warnline">{warnText}</div>{/if}
            </div>
            <div class="rowside">
              {#if editingHost === rule.hostname}
                <input class="portinput" type="number" min="1" max="65535" bind:value={editPort} use:focusInput on:keydown={(e) => editKey(e, rule)} on:blur={() => simpanEdit(rule)} disabled={busy !== ''} />
              {:else if rule.source === 'utama'}
                <span class="portval" title="Port panel ControlPetro, tidak bisa diubah">:{rule.port}</span>
              {:else}
                <button class="portbtn" disabled={busy !== ''} on:click={() => mulaiEdit(rule)} title="Klik buat ubah port">:{rule.port}</button>
              {/if}
              <DotMenu disabled={busy !== ''} items={menuItems(rule)} />
            </div>
          </div>
        {/each}
      </div>
    {:else if filtering}
      <p class="muted2">Tidak ada domain yang cocok dengan filter.</p>
    {:else}
      <p class="muted2">Belum ada domain.</p>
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
  .filterrow{display:flex;align-items:center;gap:6px;flex-wrap:wrap;margin-top:10px}
  .chip{border:1px solid var(--border);background:none;border-radius:999px;padding:4px 12px;font-size:12px;font-weight:600;color:var(--muted);cursor:pointer}
  .chip.active{background:var(--text);border-color:var(--text);color:var(--bg)}
  .extralist{margin-top:12px;display:flex;flex-direction:column;gap:8px}
  .extrarow{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;background:rgba(255,255,255,.04);border:1px solid var(--border);border-radius:12px;padding:10px 12px}
  .extrahost{font-size:14px;word-break:break-all;min-width:0;flex:1}
  .hostline{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
  .subline{font-size:12px;margin-top:2px;word-break:break-all}
  .rowside{display:flex;align-items:center;gap:8px;flex:none}
  .tag{display:inline-block;padding:2px 8px;border:1px solid var(--border);border-radius:999px;font-size:11px;color:var(--muted)}
  .statusbadge{display:inline-block;padding:2px 8px;border-radius:999px;font-size:11px;font-weight:700}
  .statusbadge.ok{background:rgba(52,199,89,.16);color:#34C759}
  .statusbadge.warn{background:rgba(255,159,10,.16);color:#FF9F0A}
  .statusbadge.bad{background:rgba(255,59,48,.14);color:#FF3B30}
  .statusbadge.mute{background:var(--card2);color:var(--muted)}
  .portbtn{border:1px solid var(--border);background:var(--card2);border-radius:8px;padding:4px 10px;font-size:14px;font-weight:600;cursor:pointer;color:var(--text)}
  .portbtn:hover:not(:disabled){border-color:var(--text)}
  .portbtn:disabled{opacity:.5;cursor:default}
  .portval{font-size:14px;font-weight:600}
  .portinput{width:96px;padding:6px 8px;font-size:14px}
  .warnline{display:block;color:#FF9F0A;font-size:12px;margin-top:4px}
  .errline{display:block;color:#FF3B30;font-size:12px;margin-top:4px}
  .preview{margin:10px 0 0;font-size:14px;color:var(--muted)}
  .preview b{color:var(--text)}
</style>
