<script>
  import { onDestroy, tick } from 'svelte';
  import Icon from './Icon.svelte';

  // Menu aksi tiga titik. items: [{ label, icon, danger, onSelect }]
  // Menu diposisikan fixed dari posisi tombol (bukan absolute di dalam card),
  // supaya tidak terpotong oleh overflow card dan selalu terlihat penuh.
  export let items = [];
  export let label = 'Menu aksi';
  export let disabled = false;

  let open = false;
  let btnEl, menuEl;
  let menuStyle = '';

  async function openMenu() {
    open = true;
    await tick();
    const r = btnEl.getBoundingClientRect();
    const mw = menuEl ? menuEl.offsetWidth : 200;
    const mh = menuEl ? menuEl.offsetHeight : 120;
    let left = Math.min(r.right - mw, window.innerWidth - 8);
    if (left < 8) left = 8;
    let top = r.bottom + 6;
    if (top + mh > window.innerHeight - 8) top = Math.max(8, r.top - mh - 6);
    menuStyle = 'left:' + left + 'px;top:' + top + 'px;';
    document.addEventListener('click', onDocClick, true);
    document.addEventListener('keydown', onKey);
    window.addEventListener('scroll', close, true);
    window.addEventListener('resize', close);
  }

  function close() {
    if (!open) return;
    open = false;
    document.removeEventListener('click', onDocClick, true);
    document.removeEventListener('keydown', onKey);
    window.removeEventListener('scroll', close, true);
    window.removeEventListener('resize', close);
  }

  function onDocClick(e) {
    if (btnEl && btnEl.contains(e.target)) return;
    if (menuEl && menuEl.contains(e.target)) return;
    close();
  }

  function onKey(e) {
    if (e.key === 'Escape') { close(); if (btnEl) btnEl.focus(); }
  }

  function toggle() {
    if (disabled) return;
    if (open) close(); else openMenu();
  }

  function pick(item) {
    close();
    if (item.onSelect) item.onSelect();
  }

  onDestroy(close);
</script>

<button class="iconbtn dotbtn" bind:this={btnEl} on:click={toggle} aria-label={label} aria-haspopup="menu" aria-expanded={open} {disabled}>
  <Icon name="dots" size={18} />
</button>
{#if open}
  <div class="dotmenu" role="menu" bind:this={menuEl} style={menuStyle}>
    {#each items as item}
      <button role="menuitem" class="dotitem" class:danger={item.danger} on:click={() => pick(item)}>
        {#if item.icon}<Icon name={item.icon} size={15} />{/if} {item.label}
      </button>
    {/each}
  </div>
{/if}

<style>
  .dotbtn{width:36px;height:36px;flex:none}
  .dotmenu{position:fixed;z-index:60;min-width:188px;padding:6px;background:var(--glass-bg-strong);border:1px solid var(--glass-border);border-radius:14px;box-shadow:var(--glass-inset),0 16px 48px rgba(0,0,0,.22)}
  .dotitem{display:flex;align-items:center;gap:8px;width:100%;padding:10px 12px;border:none;border-radius:9px;background:transparent;color:var(--text);font-size:14px;font-weight:500;text-align:left}
  .dotitem:hover{background:var(--card2)}
  .dotitem.danger{color:#FF3B30}
</style>
