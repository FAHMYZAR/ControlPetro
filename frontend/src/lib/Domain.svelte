<script>
  import { onDestroy, onMount } from 'svelte';
  import Icon from './Icon.svelte';
  import DomainDashboard from './DomainDashboard.svelte';
  import DomainCloudflare from './DomainCloudflare.svelte';
  import DomainIngress from './DomainIngress.svelte';

  // Shell halaman Domain: 3 sub-tab (Dashboard / Cloudflare / Ingress) + seluruh
  // logika API. Tab-tab hanya menampilkan data dan memanggil callback dari sini,
  // supaya kontrak API dan perilaku backend tetap sama seperti sebelum refactor.
  const TABS = [
    { id: 'dashboard', label: 'Dashboard', icon: 'apps' },
    { id: 'cloudflare', label: 'Cloudflare', icon: 'globe' },
    { id: 'ingress', label: 'Ingress', icon: 'route' },
  ];
  let tab = 'dashboard';

  let domain = null, loading = true;
  let err = '';
  let busy = ''; // 'connect' | 'setup' | 'restart' | 'disconnect' | 'status' | 'extraAdd' | 'extraDel' | 'extraPort' | 'ingressPort' | 'zoneSave' | 'zoneDel' | 'ingressAdd' | 'ingressDel'
  let ingress = null, ingressErr = '';
  let zonesCache = null;
  let pollTimer = null;

  function syncTabFromHash() {
    const parts = location.hash.replace('#', '').split('/');
    if (parts[0] !== 'domain') return;
    const t = parts[1] || 'dashboard';
    if (TABS.some((x) => x.id === t)) tab = t;
  }

  function goTab(t) {
    const target = '#domain/' + t;
    if (location.hash === target) tab = t;
    else location.hash = 'domain/' + t; // hashchange -> syncTabFromHash
  }

  async function loadStatus(retry = 0, quiet = false) {
    if (!quiet) busy = 'status';
    try {
      const r = await fetch('/api/domain/status', { credentials: 'same-origin' });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal memuat status domain');
      domain = d.domain || null;
      err = '';
    } catch (e) {
      // Retry otomatis 2x (tiap 1.5 dtk) buat error transient,
      // misal server lagi sibuk restart tunnel habis tambah/hapus domain.
      if (retry < 2) {
        await new Promise((ok) => setTimeout(ok, 1500));
        return loadStatus(retry + 1, quiet);
      }
      // Polling berkala gagal diam-diam: data lama dipertahankan, tanpa kedip error.
      if (!quiet) err = e.message;
    }
    if (!quiet) { busy = ''; loading = false; }
  }

  async function loadIngress(quiet = false) {
    try {
      const r = await fetch('/api/domain/ingress', { credentials: 'same-origin' });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal memuat ingress');
      ingress = d; ingressErr = '';
    } catch (e) {
      if (!quiet) ingressErr = e.message;
    }
  }

  async function loadZones() {
    if (zonesCache) return { ok: true, zones: zonesCache };
    try {
      const r = await fetch('/api/domain/zones', { credentials: 'same-origin' });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal ambil zones');
      zonesCache = d.zones || [];
      return { ok: true, zones: zonesCache };
    } catch (e) { return { ok: false, error: e.message }; }
  }

  function validSubdomain(s) { return /^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$/.test(s); }
  function validHostname(h) { return /^(?=.{1,253}$)([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,}$/.test(h); }

  async function connect(apiToken) {
    if (!apiToken || !apiToken.trim()) return { ok: false, error: 'API token wajib diisi.' };
    busy = 'connect';
    try {
      const r = await fetch('/api/domain/connect', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ apiToken: apiToken.trim() }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal hubungkan Cloudflare');
      zonesCache = null; // token baru -> zone list bisa berbeda
      return { ok: true, zones: d.zones || [] };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function setup(zoneId, subdomain) {
    if (!zoneId) return { ok: false, error: 'Pilih zone dulu.' };
    if (!validSubdomain(subdomain)) return { ok: false, error: 'Subdomain tidak valid. Pakai huruf kecil, angka, dan dash, tanpa spasi. Contoh: srv9' };
    busy = 'setup';
    try {
      const r = await fetch('/api/domain/setup', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ zoneId, subdomain }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal pasang domain');
      await loadStatus();
      await loadIngress();
      return { ok: true };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function restart() {
    err = ''; busy = 'restart';
    try {
      const r = await fetch('/api/domain/restart', { method: 'POST', credentials: 'same-origin' });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal restart tunnel');
      await loadStatus();
      return { ok: true };
    } catch (e) { err = e.message; return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function disconnect() {
    busy = 'disconnect';
    try {
      const r = await fetch('/api/domain/disconnect', { method: 'POST', credentials: 'same-origin' });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal putuskan domain');
      await loadStatus();
      await loadIngress();
      return { ok: true };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function extraAdd({ zoneId, subdomain, port }) {
    if (!zoneId) return { ok: false, error: 'Pilih zone dulu.' };
    if (!validSubdomain(subdomain)) return { ok: false, error: 'Subdomain tidak valid. Pakai huruf kecil, angka, dan dash, tanpa spasi.' };
    if (!Number.isInteger(port) || port < 1 || port > 65535) return { ok: false, error: 'Port harus angka 1-65535.' };
    busy = 'extraAdd';
    try {
      const r = await fetch('/api/domain/extra/add', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ zoneId, subdomain, port }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal tambah domain');
      await loadStatus();
      await loadIngress();
      return { ok: true };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function extraDelete(hostname) {
    busy = 'extraDel';
    try {
      const r = await fetch('/api/domain/extra/delete', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ hostname }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal hapus domain');
      await loadStatus();
      await loadIngress();
      return { ok: true };
    } catch (e) { err = e.message; return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function extraPort({ hostname, port }) {
    if (!Number.isInteger(port) || port < 1 || port > 65535) return { ok: false, error: 'Port harus angka 1-65535.' };
    busy = 'extraPort';
    try {
      const r = await fetch('/api/domain/extra/port', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ hostname, port }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal ubah port');
      await loadStatus(0, true);
      await loadIngress(true);
      return { ok: true, warning: d.warning || '' };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function ingressPort({ hostname, port }) {
    if (!Number.isInteger(port) || port < 1 || port > 65535) return { ok: false, error: 'Port harus angka 1-65535.' };
    busy = 'ingressPort';
    try {
      const r = await fetch('/api/domain/ingress/port', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ hostname, port }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal ubah port');
      await loadStatus(0, true);
      await loadIngress(true);
      return { ok: true, warning: d.warning || '' };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function zoneSave({ zoneId, fallbackOrigin }) {
    if (!zoneId) return { ok: false, error: 'Pilih zone dulu.' };
    if (!validHostname(fallbackOrigin)) return { ok: false, error: 'Fallback origin tidak valid. Isi hostname lengkap, contoh: almaatafest2026.web.id' };
    busy = 'zoneSave';
    try {
      const r = await fetch('/api/domain/ingress/zone', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ zoneId, fallbackOrigin }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal simpan config SaaS');
      await loadIngress();
      return { ok: true };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function zoneDelete(zoneId) {
    busy = 'zoneDel';
    try {
      const r = await fetch('/api/domain/ingress/zone/delete', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ zoneId }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal hapus zone');
      await loadIngress();
      return { ok: true };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function ingressAdd({ hostname, port, zoneId }) {
    if (!validHostname(hostname)) return { ok: false, error: 'Hostname tidak valid. Isi hostname lengkap, contoh: app.contoh.com' };
    if (!Number.isInteger(port) || port < 1 || port > 65535) return { ok: false, error: 'Port harus angka 1-65535.' };
    busy = 'ingressAdd';
    try {
      const r = await fetch('/api/domain/ingress/add', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ hostname, port, zoneId: zoneId || undefined }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal tambah ingress');
      await loadIngress();
      await loadStatus(0, true);
      return { ok: true, hostname: d.hostname, cnameTarget: d.cnameTarget };
    } catch (e) { return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  async function ingressDelete(hostname) {
    busy = 'ingressDel';
    try {
      const r = await fetch('/api/domain/ingress/delete', { method: 'POST', credentials: 'same-origin', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ hostname }) });
      const d = await r.json().catch(() => ({}));
      if (!r.ok) throw new Error(d.error || 'gagal hapus ingress');
      await loadIngress();
      await loadStatus(0, true);
      return { ok: true };
    } catch (e) { ingressErr = e.message; return { ok: false, error: e.message }; }
    finally { busy = ''; }
  }

  onMount(() => {
    syncTabFromHash();
    loadStatus();
    loadIngress();
    window.addEventListener('hashchange', syncTabFromHash);
    // Auto-refresh ringan tiap 30 dtk (mode quiet: tanpa kedip loading/error).
    pollTimer = setInterval(() => {
      if (document.hidden) return;
      loadStatus(0, true);
      loadIngress(true);
    }, 30000);
  });

  onDestroy(() => {
    window.removeEventListener('hashchange', syncTabFromHash);
    if (pollTimer) clearInterval(pollTimer);
  });
</script>

<div class="anim-slide-up">
  <h2 class="title">Domain</h2>
  <p class="sub">Domain publik untuk ControlPetro lewat Cloudflare Tunnel.</p>

  <div class="tabnav">
    <div class="seg" role="tablist" aria-label="Sub-navigasi Domain">
      {#each TABS as t}
        <button role="tab" aria-selected={tab === t.id} class:active={tab === t.id} on:click={() => goTab(t.id)}>
          <Icon name={t.icon} size={15} /> {t.label}
        </button>
      {/each}
    </div>
  </div>

  {#if tab === 'dashboard'}
    <DomainDashboard {domain} {loading} {err} {busy} onRestart={restart} onRefresh={() => loadStatus()} onGoTab={goTab} />
  {:else if tab === 'cloudflare'}
    <DomainCloudflare {domain} {loading} {err} {busy} {ingress} {ingressErr} onConnect={connect} onSetup={setup} onRestart={restart} onDisconnect={disconnect} onExtraAdd={extraAdd} onExtraDelete={extraDelete} onExtraPort={extraPort} onIngressPort={ingressPort} onRefreshIngress={() => loadIngress()} onLoadZones={loadZones} />
  {:else if tab === 'ingress'}
    <DomainIngress {ingress} {ingressErr} {busy} onZoneSave={zoneSave} onZoneDelete={zoneDelete} onIngressAdd={ingressAdd} onIngressDelete={ingressDelete} onRefreshIngress={() => loadIngress()} onLoadZones={loadZones} />
  {/if}
</div>

<style>
  .title{font-size:24px;letter-spacing:-.02em;margin:4px 0 4px}
  .sub{color:var(--muted);font-size:14px;margin:0 0 12px}
  /* Sticky di bawah topbar (63px) supaya sub-tab tetap terlihat saat scroll. */
  .tabnav{position:sticky;top:63px;z-index:25;background:var(--bg);padding:4px 0 12px}
  .tabnav .seg button{display:flex;align-items:center;justify-content:center;gap:6px;white-space:nowrap}
</style>
