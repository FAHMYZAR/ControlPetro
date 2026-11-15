<script>
  import Icon from './Icon.svelte';
  import DotMenu from './DotMenu.svelte';

  export let ingress = null;
  export let ingressErr = '';
  export let busy = '';
  export let onZoneSave = async () => ({ ok: false, error: '' });
  export let onZoneDelete = async () => ({ ok: false, error: '' });
  export let onIngressAdd = async () => ({ ok: false, error: '' });
  export let onIngressDelete = async () => ({});
  export let onRefreshIngress = async () => {};
  export let onLoadZones = async () => ({ ok: false, error: '' });

  let showZoneForm = false, editingZoneId = '', zoneFormZoneId = '', zoneFormFallback = '', errZone = '', zoneOptions = [];
  let searchRoute = '', routePage = 1;
  let showIngressAdd = false, ingressHostname = '', ingressPort = '', ingressZoneId = '', errIngress = '', cnameInfo = null;

  // Fallback ke field `saas` lama kalau backend yang tersaji belum yang baru.
  $: zones = (ingress && ingress.saasZones) || (ingress && ingress.saas ? [{ zoneId: '', zoneName: ingress.saas.zoneName, fallbackOrigin: ingress.saas.fallbackOrigin }] : []);
  $: rules = (ingress && ingress.rules) || [];
  $: customs = rules.filter((r) => r.source === 'custom');
  // Card routing hanya menampilkan custom hostname, 5 per halaman.
  $: routeFiltered = customs.filter((r) => {
    const q = searchRoute.trim().toLowerCase();
    return !q || (r.hostname || '').toLowerCase().includes(q);
  });
  $: routePages = Math.max(1, Math.ceil(routeFiltered.length / 5));
  $: routePageClamped = Math.min(routePage, routePages);
  $: routeShown = routeFiltered.slice((routePageClamped - 1) * 5, routePageClamped * 5);
  $: searchRoute, routePage = 1; // ganti pencarian -> balik ke halaman 1

  // Badge status dari hasil backend: active hijau, pending kuning, gagal merah, sisanya netral.
  function statusBadge(status) {
    const s = String(status || '').toLowerCase();
    if (s === 'active') return { label: 'Active', cls: 'ok' };
    if (s.startsWith('pending') || s === 'initializing') return { label: 'Pending', cls: 'warn' };
    if (s === 'failed' || s === 'error') return { label: 'Error', cls: 'bad' };
    if (!s || s === 'unknown') return { label: 'Unknown', cls: 'mute' };
    return { label: status, cls: 'mute' };
  }

  async function salinTeks(teks) {
    try { await navigator.clipboard.writeText(teks); } catch {}
  }

  async function bukaZoneForm(zone) {
    errZone = '';
    editingZoneId = zone ? zone.zoneId : '';
    zoneFormFallback = zone ? (zone.fallbackOrigin || '') : '';
    showZoneForm = true;
    if (!zone && !zoneOptions.length) {
      const r = await onLoadZones();
      if (!r.ok) { errZone = r.error || 'gagal ambil zones'; return; }
      zoneOptions = r.zones || [];
    }
    zoneFormZoneId = zone ? zone.zoneId : (zoneOptions.length ? zoneOptions[0].id : '');
  }

  async function simpanZone() {
    const r = await onZoneSave({ zoneId: editingZoneId || zoneFormZoneId, fallbackOrigin: zoneFormFallback.trim().toLowerCase() });
    if (!r.ok) { errZone = r.error || 'gagal simpan config SaaS'; return; }
    showZoneForm = false; editingZoneId = '';
  }

  async function hapusZone(zone) {
    if (!window.confirm('Hapus zone ' + (zone.zoneName || zone.zoneId) + ' dari daftar? Setting SaaS di dashboard Cloudflare tidak diubah.')) return;
    const r = await onZoneDelete(zone.zoneId);
    if (!r.ok) errZone = r.error || 'gagal hapus zone';
  }

  function bukaIngressForm() {
    showIngressAdd = true; errIngress = '';
    ingressZoneId = zones.length ? zones[0].zoneId : '';
  }

  async function tambahIngress() {
    const r = await onIngressAdd({ hostname: ingressHostname.trim().toLowerCase(), port: parseInt(ingressPort, 10), zoneId: ingressZoneId });
    if (!r.ok) { errIngress = r.error || 'gagal tambah ingress'; return; }
    cnameInfo = { hostname: r.hostname, target: r.cnameTarget };
    showIngressAdd = false; ingressHostname = ''; ingressPort = '';
  }

  async function hapusIngress(hostname) {
    if (!window.confirm('Hapus ingress ' + hostname + '? Custom hostname di Cloudflare ikut dihapus. DNS milik pemilik domain tidak disentuh.')) return;
    await onIngressDelete(hostname);
  }

  async function salinCname() {
    if (!cnameInfo) return;
    try { await navigator.clipboard.writeText(cnameInfo.target); } catch {}
  }
</script>

<div class="card">
  <div class="row1">
    <h3>Zone SaaS</h3>
    {#if zones.length && !showZoneForm}
      <button class="btn small" disabled={busy !== ''} on:click={() => bukaZoneForm(null)}><Icon name="plus" size={14} /> Tambah Zone</button>
    {/if}
  </div>
  {#if !ingress}
    <p class="muted2">Memuat config SaaS...</p>
  {:else if !zones.length}
    <p class="muted2">Belum ada zone SaaS. Atur dulu sebelum menambah custom hostname.</p>
    {#if !showZoneForm}
      <button class="btn small" style="margin-top:10px" disabled={busy !== ''} on:click={() => bukaZoneForm(null)}>Atur Zone SaaS</button>
    {/if}
  {:else}
    <div class="extralist">
      {#each zones as z}
        <div class="extrarow">
          <div class="extrahost">
            <b>{z.zoneName}</b>
            <span class="muted2">· Fallback origin: <code>{z.fallbackOrigin}</code></span>
          </div>
          <DotMenu disabled={busy !== ''} items={[
            { label: 'Ubah fallback origin', icon: 'edit', onSelect: () => bukaZoneForm(z) },
            { label: 'Hapus zone', icon: 'trash', danger: true, onSelect: () => hapusZone(z) },
          ]} />
        </div>
      {/each}
    </div>
  {/if}
  {#if errZone}<p class="err">{errZone}</p>{/if}
  {#if showZoneForm}
    {#if editingZoneId}
      <p class="muted2">Zone: <b>{(zones.find((z) => z.zoneId === editingZoneId) || {}).zoneName || editingZoneId}</b></p>
    {:else}
      <label class="lbl">Zone SaaS (zone tempat Custom Hostnames diaktifkan)</label>
      <select bind:value={zoneFormZoneId}>
        {#each zoneOptions as z}<option value={z.id}>{z.name}</option>{/each}
      </select>
    {/if}
    <label class="lbl">Fallback Origin</label>
    <input placeholder="contoh: almaatafest2026.web.id" bind:value={zoneFormFallback} />
    <p class="muted2">Hostname fallback yang sudah aktif di dashboard Cloudflare (SSL/TLS → Custom Hostnames). Pemilik domain cukup CNAME ke hostname ini.</p>
    <div class="rowbtn" style="margin-top:10px">
      <button class="btn primary small" disabled={busy !== ''} on:click={simpanZone}>{busy === 'zoneSave' ? 'Memproses...' : 'Simpan'}</button>
      <button class="btn small" disabled={busy !== ''} on:click={() => { showZoneForm = false; editingZoneId = ''; errZone = ''; }}>Batal</button>
    </div>
  {/if}
</div>

<div class="card" style="margin-top:12px">
  <div class="row1">
    <h3>Custom Hostname</h3>
    <button class="btn small" disabled={busy !== ''} on:click={onRefreshIngress}><Icon name="refresh" size={14} /> Refresh Status</button>
  </div>
  <p class="muted2">Domain milik pihak lain (DNS-nya di luar akun ini) yang diarahkan ke sini lewat 1 CNAME.</p>
  {#if ingressErr}
    <p class="err">{ingressErr}</p>
  {:else if !ingress}
    <p class="muted2">Memuat custom hostname...</p>
  {:else if customs.length}
    <div class="extralist">
      {#each customs as rule}
        {@const badge = statusBadge(rule.status)}
        <div class="extrarow">
          <div class="extrahost">
            <b>{rule.hostname}</b>
            <span class="muted2">→ port {rule.port}</span>
            <span class="statusbadge {badge.cls}">{badge.label}</span>
            {#if rule.zoneName}<span class="tag">{rule.zoneName}</span>{/if}
            {#if rule.sslStatus}<span class="muted2"> · sertifikat {rule.sslStatus}</span>{/if}
            {#if rule.expiresOn}<span class="muted2"> · s.d. {rule.expiresOn.slice(0, 10)}</span>{/if}
          </div>
          <DotMenu disabled={busy !== ''} items={[
            { label: 'Salin hostname', icon: 'file', onSelect: () => salinTeks(rule.hostname) },
            { label: 'Hapus custom hostname', icon: 'trash', danger: true, onSelect: () => hapusIngress(rule.hostname) },
          ]} />
        </div>
      {/each}
    </div>
  {:else}
    <p class="muted2">Belum ada custom hostname.</p>
  {/if}
  {#if ingress && ingress.cfErrors && ingress.cfErrors.length}
    {#each ingress.cfErrors as ce}
      <p class="err">Status Cloudflare ({ce.zoneName}) tidak bisa dibaca: {ce.error}. Token API butuh izin Zone → SSL and Certificates → Edit.</p>
    {/each}
  {:else if ingress && ingress.cfError}
    <p class="err">Status Cloudflare tidak bisa dibaca: {ingress.cfError}. Token API butuh izin Zone → SSL and Certificates → Edit.</p>
  {/if}
  {#if cnameInfo}
    <div class="cnamebox">
      <p style="margin:0">Pasang record ini di DNS pemilik domain:</p>
      <p style="margin:8px 0 0"><code>CNAME {cnameInfo.hostname} → {cnameInfo.target}</code></p>
      <button class="btn small" style="margin-top:10px" on:click={salinCname}>Salin target CNAME</button>
    </div>
  {/if}
  {#if ingress && zones.length && !showIngressAdd}
    <button class="btn small" style="margin-top:12px" disabled={busy !== ''} on:click={bukaIngressForm}><Icon name="plus" size={14} /> Custom Hostname</button>
  {:else if ingress && zones.length}
    <label class="lbl">Hostname Lengkap</label>
    <input placeholder="contoh: app.contoh.com" bind:value={ingressHostname} />
    <label class="lbl">Port Internal</label>
    <input type="number" placeholder="contoh: 3110" bind:value={ingressPort} min="1" max="65535" />
    {#if zones.length > 1}
      <label class="lbl">Zone SaaS</label>
      <select bind:value={ingressZoneId}>
        {#each zones as z}<option value={z.zoneId}>{z.zoneName}</option>{/each}
      </select>
    {:else}
      <p class="muted2">Zone: <b>{zones[0].zoneName}</b></p>
    {/if}
    {#if errIngress}<p class="err">{errIngress}</p>{/if}
    <div class="rowbtn" style="margin-top:10px">
      <button class="btn primary small" disabled={busy !== ''} on:click={tambahIngress}>{busy === 'ingressAdd' ? 'Memproses...' : 'Tambah'}</button>
      <button class="btn small" disabled={busy !== ''} on:click={() => { showIngressAdd = false; errIngress = ''; }}>Batal</button>
    </div>
  {/if}
</div>

<div class="card" style="margin-top:12px">
  <div class="row1">
    <h3>Ingress Routing</h3>
    <div class="rowbtn">
      <span class="muted2" style="margin-top:0">{customs.length} custom</span>
      <button class="btn small" disabled={busy !== ''} on:click={onRefreshIngress}><Icon name="refresh" size={14} /> Refresh</button>
    </div>
  </div>
  <p class="muted2">Custom hostname yang diteruskan tunnel ke port internal.</p>
  <div class="searchrow">
    <Icon name="search" size={16} />
    <input class="searchinput" placeholder="Cari hostname..." bind:value={searchRoute} />
  </div>
  {#if ingressErr}
    <p class="err">{ingressErr}</p>
  {:else if !ingress}
    <p class="muted2">Memuat routing...</p>
  {:else if routeShown.length}
    <div class="extralist">
      {#each routeShown as rule}
        <div class="extrarow">
          <div class="extrahost">
            <b>{rule.hostname}</b>
            <span class="muted2">→ localhost:{rule.port}</span>
          </div>
        </div>
      {/each}
    </div>
    {#if routePages > 1}
      <div class="pager">
        <button class="btn small" disabled={routePageClamped <= 1} on:click={() => routePage = routePageClamped - 1}>Sebelumnya</button>
        <span class="muted2" style="margin-top:0">Halaman {routePageClamped} dari {routePages}</span>
        <button class="btn small" disabled={routePageClamped >= routePages} on:click={() => routePage = routePageClamped + 1}>Berikutnya</button>
      </div>
    {/if}
  {:else if searchRoute.trim()}
    <p class="muted2">Tidak ada custom hostname yang cocok dengan pencarian.</p>
  {:else}
    <p class="muted2">Belum ada aturan routing custom.</p>
  {/if}
</div>

<style>
  h3{margin:0;font-size:16px}
  .muted2{color:var(--muted);font-size:13px;margin:8px 0 0}
  .row1{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
  .rowbtn{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
  .lbl{display:block;font-size:13px;font-weight:600;margin:14px 0 6px}
  .err{color:#FF3B30;font-size:13px;margin:10px 0 0}
  .searchrow{display:flex;align-items:center;gap:8px;margin-top:12px}
  .searchrow .searchinput{flex:1}
  .extralist{margin-top:12px;display:flex;flex-direction:column;gap:8px}
  .extrarow{display:flex;align-items:center;justify-content:space-between;gap:10px;background:rgba(255,255,255,.04);border:1px solid var(--border);border-radius:12px;padding:10px 12px}
  .extrahost{font-size:14px;word-break:break-all;min-width:0}
  .extrahost .muted2{margin-left:6px}
  .tag{display:inline-block;margin-left:8px;padding:2px 8px;border:1px solid var(--border);border-radius:999px;font-size:11px;color:var(--muted)}
  .statusbadge{display:inline-block;margin-left:8px;padding:2px 8px;border-radius:999px;font-size:11px;font-weight:700}
  .statusbadge.ok{background:rgba(52,199,89,.16);color:#34C759}
  .statusbadge.warn{background:rgba(255,159,10,.16);color:#FF9F0A}
  .statusbadge.bad{background:rgba(255,59,48,.14);color:#FF3B30}
  .statusbadge.mute{background:var(--card2);color:var(--muted)}
  .cnamebox{margin-top:12px;background:rgba(255,255,255,.04);border:1px solid var(--border);border-radius:12px;padding:12px;font-size:14px;word-break:break-all}
  .pager{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-top:12px}
</style>
