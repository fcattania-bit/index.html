<!DOCTYPE html>
<html lang="es-AR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Sistema ER9 - Control de Flota y Dron V10.2</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root {
      --bg-main: #0B0F19; --bg-panel: #111827; --bg-card: #1F2937; --border-color: #374151;
      --text-main: #F9FAFB; --text-muted: #9CA3AF; --accent-cyan: #06B6D4; --accent-green: #10B981;
      --accent-red: #EF4444; --accent-wilson: #8B5CF6; --accent-maps: #2563EB; --accent-wsp: #25D366; --accent-drone: #F59E0B;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: 'Inter', sans-serif; background-color: var(--bg-main); color: var(--text-main); height: 100vh; width: 100vw; display: flex; flex-direction: row; overflow: hidden; }
    .mapa-modo-noche { filter: brightness(0.6) invert(1) contrast(3) hue-rotate(200deg) saturate(0.3) brightness(0.7); }

    .dashboard-alerta-marco {
      position: fixed; inset: 0; pointer-events: none; z-index: 2500;
      border: 4px solid transparent; box-shadow: inset 0 0 0 0 rgba(239, 68, 68, 0);
      opacity: 0; transition: opacity 0.2s ease;
    }
    body.alerta-marco-activa .dashboard-alerta-marco {
      opacity: 1; border-color: rgba(239, 68, 68, 0.95);
      animation: parpadeoMarcoAlerta 0.85s infinite alternate ease-in-out;
    }
    @keyframes parpadeoMarcoAlerta {
      0% { border-color: rgba(239, 68, 68, 0.35); box-shadow: inset 0 0 18px rgba(239, 68, 68, 0.25), 0 0 12px rgba(239, 68, 68, 0.3); }
      100% { border-color: rgba(239, 68, 68, 1); box-shadow: inset 0 0 42px rgba(239, 68, 68, 0.6), 0 0 30px rgba(239, 68, 68, 0.85); }
    }

    #sidebar { width: 350px; min-width: 310px; height: 100vh; background-color: var(--bg-panel); border-right: 1px solid var(--border-color); display: flex; flex-direction: column; z-index: 1000; box-shadow: 4px 0 20px rgba(0,0,0,0.5); }
    .header-panel { flex-shrink: 0; padding: 10px 12px; background: linear-gradient(180deg, #162032 0%, var(--bg-panel) 100%); border-bottom: 1px solid var(--border-color); display: flex; flex-direction: column; gap: 7px; max-height: 62vh; overflow-y: auto; }
    .header-panel.wilson-hablando-panel, body.wilson-hablando-activo .header-panel { border-bottom-color: #22D3EE; box-shadow: inset 0 -2px 18px rgba(37, 99, 235, 0.45), 0 4px 22px rgba(34, 211, 238, 0.32); }

    .title-row { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 6px; }
    .title-row h1 { font-size: 1rem; font-weight: 800; letter-spacing: 0.5px; color: var(--accent-cyan); }

    .wilson-boca-abstracta { display: inline-flex; align-items: center; justify-content: center; width: 26px; height: 14px; border-radius: 999px; background: rgba(37, 99, 235, 0.16); border: 1px solid rgba(56, 189, 248, 0.5); padding: 0 4px; }
    .wilson-boca-abstracta .labio-linea { width: 14px; height: 2.5px; border-radius: 999px; background: #38BDF8; transition: all 0.12s ease; }
    body.wilson-hablando-activo .wilson-boca-abstracta { background: rgba(6, 182, 212, 0.28); border-color: #22D3EE; box-shadow: 0 0 12px rgba(34, 211, 238, 0.8); }
    body.wilson-hablando-activo .wilson-boca-abstracta .labio-linea { height: 7px; width: 17px; background: #E0F2FE; box-shadow: 0 0 9px #22D3EE; animation: modularBocaAbstracta 0.24s infinite alternate ease-in-out; }
    @keyframes modularBocaAbstracta { 0% { transform: scaleX(0.75) scaleY(0.55); } 50% { transform: scaleX(1.18) scaleY(1.25); } 100% { transform: scaleX(0.9) scaleY(0.75); } }

    .wilson-badge { display: flex; align-items: center; gap: 5px; background: rgba(139, 92, 246, 0.15); border: 1px solid var(--accent-wilson); color: #DDD6FE; padding: 4px 8px; border-radius: 16px; font-size: 0.7rem; font-weight: 700; cursor: pointer; }
    .wilson-badge.hablando-neon, body.wilson-hablando-activo .wilson-badge { background: linear-gradient(90deg, rgba(37, 99, 235, 0.55) 0%, rgba(6, 182, 212, 0.5) 100%); border: 1.5px solid #22D3EE; color: #FFFFFF; box-shadow: 0 0 12px #22D3EE; }

    .wilson-dot { width: 6px; height: 6px; border-radius: 50%; background-color: var(--accent-wilson); animation: pulse 1.5s infinite; }
    body.wilson-hablando-activo .wilson-dot { width: 8px; height: 8px; background-color: #22D3EE; animation: none; }

    .wilson-bars { display: inline-flex; align-items: center; gap: 2px; height: 11px; margin-left: 1px; }
    .wilson-bars span { display: inline-block; width: 2px; height: 4px; border-radius: 2px; background: #C4B5FD; opacity: 0.45; }
    body.wilson-hablando-activo .wilson-bars span { opacity: 1; background: #22D3EE; animation: ondaVozBarra 0.35s infinite ease-in-out alternate; }
    .wilson-bars span:nth-child(2) { animation-delay: 0.1s; }
    .wilson-bars span:nth-child(3) { animation-delay: 0.2s; }
    .wilson-bars span:nth-child(4) { animation-delay: 0.3s; }
    @keyframes ondaVozBarra { 0% { height: 3px; } 100% { height: 11px; } }
    @keyframes pulse { 0% { opacity: 0.4; } 50% { opacity: 1; } 100% { opacity: 0.4; } }

    .caja-consulta-wilson { display: flex; align-items: center; gap: 4px; }
    .caja-consulta-wilson input { background: rgba(17, 24, 39, 0.95); border: 1px solid var(--accent-wilson); color: #fff; padding: 5px 8px; border-radius: 6px; font-size: 0.73rem; outline: none; width: 108px; }
    .caja-consulta-wilson input::placeholder { color: var(--text-muted); }
    .btn-enviar-consulta { background: var(--accent-wilson); border: none; color: #fff; padding: 5px 8px; border-radius: 6px; cursor: pointer; font-size: 0.73rem; }
    .btn-enviar-consulta:hover { background: #7C3AED; }

    .btn-mic-wilson { background: rgba(139, 92, 246, 0.2); border: 1px solid var(--accent-wilson); color: #DDD6FE; padding: 5px 8px; border-radius: 6px; cursor: pointer; font-size: 0.73rem; }
    .btn-mic-wilson:hover { background: var(--accent-wilson); color: #fff; }
    .btn-mic-wilson.escuchando { background: #DC2626; border: 1.5px solid #FCA5A5; color: #FFFFFF; box-shadow: 0 0 12px #EF4444; animation: latidoMicRojo 0.9s infinite; }
    @keyframes latidoMicRojo { 0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.9); } 70% { box-shadow: 0 0 0 9px rgba(239, 68, 68, 0); } 100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); } }

    #wilson-burbuja-box { display: none; background: rgba(139, 92, 246, 0.14); border: 1px solid var(--accent-wilson); border-radius: 8px; padding: 8px 10px; font-size: 0.71rem; color: #EDE9FE; flex-direction: column; gap: 6px; max-height: 220px; overflow-y: auto; }
    #wilson-burbuja-box.visible { display: flex; }
    .burbuja-top { display: flex; justify-content: space-between; align-items: center; gap: 6px; border-bottom: 1px solid rgba(139, 92, 246, 0.35); padding-bottom: 4px; }
    .burbuja-titulo { font-weight: 800; color: #C4B5FD; display: flex; align-items: center; gap: 5px; }
    .burbuja-texto-vivo { font-family: 'JetBrains Mono', monospace; font-size: 0.72rem; color: #FFFFFF; background: rgba(11, 15, 25, 0.65); padding: 5px 7px; border-radius: 5px; border: 1px dashed rgba(196, 181, 253, 0.45); min-height: 24px; word-break: break-word; }
    .burbuja-comandos-lista { display: flex; flex-direction: column; gap: 4px; line-height: 1.35; }
    .burbuja-cmd-item b { color: #06B6D4; }

    #seguimiento-banner { display: none; background: rgba(6, 182, 212, 0.16); border: 1px solid var(--accent-cyan); color: #CFFAFE; padding: 5px 9px; border-radius: 6px; font-size: 0.7rem; font-weight: 700; align-items: center; justify-content: space-between; gap: 6px; }
    #seguimiento-banner.visible { display: flex; }
    .btn-stop-seg { background: var(--accent-cyan); color: #000; border: none; border-radius: 4px; padding: 2px 7px; font-size: 0.63rem; font-weight: 800; cursor: pointer; }

    #alerta-banner { display: none; background: linear-gradient(90deg, rgba(220, 38, 38, 0.95) 0%, rgba(185, 28, 28, 0.95) 100%); border: 1px solid #f87171; color: #FFFFFF; padding: 7px 10px; border-radius: 8px; font-size: 0.73rem; font-weight: 700; align-items: center; justify-content: space-between; gap: 8px; }
    .alerta-icono-campana { display: flex; align-items: center; justify-content: center; font-size: 1rem; color: #FEE2E2; animation: repiqueCampana 1s infinite ease-in-out; }
    @keyframes repiqueCampana { 0% { transform: rotate(0); } 15% { transform: rotate(14deg); } 30% { transform: rotate(-14deg); } 45% { transform: rotate(10deg); } 60% { transform: rotate(-10deg); } 75% { transform: rotate(4deg); } 100% { transform: rotate(0); } }
    .alerta-cuerpo { display: flex; align-items: center; gap: 8px; flex: 1; }
    .btn-desactivar-alerta { background: #FFFFFF; color: #B91C1C; border: none; font-weight: 800; padding: 4px 8px; border-radius: 6px; cursor: pointer; font-size: 0.66rem; white-space: nowrap; }
    .controles-superiores-row { display: flex; gap: 6px; align-items: center; }
    .fecha-filter-box { flex: 1; display: flex; align-items: center; justify-content: space-between; background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 6px; padding: 4px 8px; }
    .fecha-filter-box label { font-size: 0.68rem; font-weight: 700; color: var(--accent-cyan); display: flex; align-items: center; gap: 4px; }
    .fecha-filter-box input[type="date"] { background: transparent; border: none; color: var(--text-main); font-family: 'JetBrains Mono', monospace; font-size: 0.7rem; font-weight: 700; outline: none; color-scheme: dark; }
    .btn-toggle-dron-master { background: rgba(245, 158, 11, 0.15); border: 1px solid var(--accent-drone); color: var(--accent-drone); padding: 4px 9px; border-radius: 6px; font-size: 0.68rem; font-weight: 800; cursor: pointer; display: flex; align-items: center; gap: 5px; white-space: nowrap; }
    .btn-toggle-dron-master.activo { background: var(--accent-drone); color: #000; }
    .drone-command-panel { background: rgba(245, 158, 11, 0.1); border: 1px solid var(--accent-drone); border-radius: 6px; padding: 7px; display: none; flex-direction: column; gap: 5px; }
    .drone-command-panel.visible { display: flex; }
    .drone-command-title { font-size: 0.68rem; font-weight: 800; color: var(--accent-drone); display: flex; align-items: center; justify-content: space-between; text-transform: uppercase; }
    .drone-buttons-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 5px; }
    .btn-drone-cmd { background-color: var(--bg-card); border: 1px solid var(--accent-drone); color: var(--text-main); padding: 5px 8px; border-radius: 4px; font-size: 0.65rem; font-weight: 700; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 5px; }
    .btn-drone-cmd:hover { background-color: var(--accent-drone); color: #000; }
    .stats-bar { display: grid; grid-template-columns: repeat(3, 1fr); gap: 5px; text-align: center; }
    .stat-item { background-color: var(--bg-card); padding: 4px 2px; border-radius: 6px; border: 1px solid var(--border-color); }
    .stat-val { font-size: 0.9rem; font-weight: 800; font-family: 'JetBrains Mono', monospace; }
    .stat-lbl { font-size: 0.58rem; color: var(--text-muted); text-transform: uppercase; }

    .btn-admin-flota { background: rgba(139, 92, 246, 0.16); border: 1px solid var(--accent-wilson); color: #DDD6FE; padding: 4px 8px; border-radius: 6px; font-size: 0.68rem; font-weight: 800; cursor: pointer; display: inline-flex; align-items: center; gap: 4px; white-space: nowrap; }
    .btn-admin-flota.desbloqueado { background: rgba(16, 185, 129, 0.22); border-color: var(--accent-green); color: #A7F3D0; }

    #panel-editar-moviles-flota { display: none; flex-direction: column; gap: 6px; background: rgba(17, 24, 39, 0.96); border: 1px solid var(--accent-cyan); border-radius: 8px; padding: 8px; }
    #panel-editar-moviles-flota.visible { display: flex; }
    .admin-flota-head { display: flex; justify-content: space-between; align-items: center; gap: 6px; font-size: 0.7rem; font-weight: 800; color: var(--accent-cyan); }
    .admin-flota-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 5px; }
    .admin-flota-full { grid-column: 1 / -1; }
    .admin-flota-field { display: flex; flex-direction: column; gap: 2px; }
    .admin-flota-field label { font-size: 0.58rem; color: var(--text-muted); text-transform: uppercase; font-weight: 700; }
    .admin-flota-field input, .admin-flota-field select { background: var(--bg-card); border: 1px solid var(--border-color); color: var(--text-main); border-radius: 5px; padding: 4px 6px; font-size: 0.68rem; outline: none; width: 100%; }
    .admin-flota-field input:focus, .admin-flota-field select:focus { border-color: var(--accent-cyan); }
    .admin-flota-acciones { display: flex; gap: 5px; margin-top: 2px; }
    .btn-guardar-flota { flex: 1; background: var(--accent-green); color: #052e16; border: none; border-radius: 6px; padding: 6px 8px; font-size: 0.68rem; font-weight: 800; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 5px; }
    .btn-nuevo-flota { background: var(--bg-card); color: var(--accent-cyan); border: 1px solid var(--accent-cyan); border-radius: 6px; padding: 6px 8px; font-size: 0.68rem; font-weight: 700; cursor: pointer; }

    #lista-moviles { flex: 1 1 auto; overflow-y: auto !important; padding: 8px; display: flex; flex-direction: column; gap: 7px; min-height: 0; }
    .card-movil { background-color: var(--bg-card); border: 1px solid var(--border-color); border-radius: 8px; padding: 9px; cursor: pointer; display: flex; flex-direction: column; gap: 5px; flex-shrink: 0; }
    .card-movil.selected { border-color: var(--accent-cyan); background-color: #1E293B; }
    .card-movil.siguiendo { border-color: #38BDF8; box-shadow: 0 0 8px rgba(56, 189, 248, 0.35); }
    .card-top { display: flex; justify-content: space-between; align-items: center; }
    .movil-nombre { font-weight: 700; font-size: 0.85rem; color: #FFF; }
    .movil-id { font-size: 0.63rem; color: var(--text-muted); font-family: 'JetBrains Mono', monospace; }
    .movil-badge { font-size: 0.58rem; font-weight: 700; padding: 2px 6px; border-radius: 10px; text-transform: uppercase; }
    .badge-movimiento { background-color: rgba(16, 185, 129, 0.2); color: var(--accent-green); border: 1px solid var(--accent-green); }
    .badge-detenido { background-color: rgba(156, 163, 175, 0.2); color: var(--text-muted); border: 1px solid var(--border-color); }
    .card-body { display: flex; justify-content: space-between; align-items: center; font-size: 0.7rem; color: var(--text-muted); flex-wrap: wrap; gap: 5px; }
    .card-telemetria-extra { display: flex; gap: 6px; align-items: center; font-family: 'JetBrains Mono', monospace; font-size: 0.65rem; flex-wrap: wrap; }
    .telemetria-pill { background: rgba(11, 15, 25, 0.6); padding: 2px 5px; border-radius: 4px; border: 1px solid rgba(55, 65, 81, 0.8); display: flex; align-items: center; gap: 3px; }
    .card-ficha-extra { display: flex; justify-content: space-between; align-items: center; gap: 6px; font-size: 0.65rem; color: #CBD5E1; flex-wrap: wrap; }
    .card-vel { font-family: 'JetBrains Mono', monospace; font-weight: 700; font-size: 0.85rem; color: var(--text-main); }
    .card-acciones { display: flex; gap: 4px; margin-top: 3px; }
    .btn-accion { flex: 1; display: flex; align-items: center; justify-content: center; gap: 3px; border: none; border-radius: 6px; padding: 5px 2px; font-size: 0.65rem; font-weight: 700; text-decoration: none; color: #FFFFFF; cursor: pointer; }
    .btn-street { background-color: var(--accent-maps); }
    .btn-wsp { background-color: var(--accent-wsp); }
    .btn-ruta { background-color: var(--accent-wilson); }
    .btn-drone { background-color: var(--accent-drone); color: #000; }
    .btn-cam { background-color: var(--accent-red); color: #FFF; }
    #map { flex: 1; height: 100vh; min-height: 420px; width: 100%; background-color: #0b0f19; position: relative; }
    .custom-movil-label { background: rgba(17, 24, 39, 0.95); border-radius: 6px; padding: 4px 8px; color: #ffffff; font-family: 'Inter', sans-serif; font-size: 11px; white-space: nowrap; text-align: center; user-select: none; cursor: pointer; }
    .neonu-detenido { box-shadow: 0 0 6px rgba(255, 165, 0, 0.7); border: 1.5px solid #ffa500; }
    .neonu-movimiento { box-shadow: 0 0 8px rgba(16, 185, 129, 0.9); border: 1.5px solid var(--accent-green); }

    .drone-cam-container { position: absolute; bottom: 20px; left: 20px; width: 290px; height: 190px; background-color: var(--bg-panel); border: 2px solid var(--accent-drone); border-radius: 8px; z-index: 1050; overflow: hidden; display: flex; flex-direction: column; box-shadow: 0 8px 24px rgba(0,0,0,0.65); }
    .drone-cam-container.oculto { display: none !important; }
    .drone-cam-header { flex-shrink: 0; background: rgba(245, 158, 11, 0.25); padding: 4px 8px; font-size: 0.65rem; font-weight: 800; color: var(--accent-drone); display: flex; justify-content: space-between; align-items: center; }
    .drone-video-wrapper { position: relative; width: 100%; flex: 1; background: #050811; overflow: hidden; }
    .drone-cam-video { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: #050811; border: none; object-fit: cover; }
    .drone-hud-overlay { position: absolute; inset: 0; pointer-events: none; display: flex; flex-direction: column; justify-content: space-between; padding: 6px 8px; font-family: 'JetBrains Mono', monospace; font-size: 0.58rem; color: #FCD34D; text-shadow: 0 1px 3px #000; }

    .drone-boca-rayita { display: inline-flex; align-items: center; justify-content: center; width: 24px; height: 12px; }
    .drone-boca-rayita .rayita { width: 12px; height: 2.5px; border-radius: 999px; background: #F59E0B; transition: transform 0.12s ease, background-color 0.12s ease; }
    .drone-cam-container.boca-activa .drone-boca-rayita .rayita, body.wilson-hablando-activo .drone-boca-rayita .rayita { width: 16px; height: 5px; background: #22D3EE; box-shadow: 0 0 8px #22D3EE; animation: bocaRayitaPulso 0.25s infinite alternate ease-in-out; }
    @keyframes bocaRayitaPulso { 0% { transform: scaleX(0.6) translateY(0px); } 50% { transform: scaleX(1.2) translateY(-1px); } 100% { transform: scaleX(0.85) translateY(1px); } }

    .movil-cam-container { position: absolute; bottom: 20px; right: 20px; width: 300px; height: 210px; background-color: var(--bg-panel); border: 2px solid var(--accent-red); border-radius: 8px; z-index: 1100; overflow: hidden; display: flex; flex-direction: column; }
    .movil-cam-container.oculto { display: none !important; }
    .movil-cam-header { flex-shrink: 0; background: rgba(239, 68, 68, 0.2); padding: 5px 8px; font-size: 0.68rem; font-weight: 800; color: #F87171; display: flex; justify-content: space-between; align-items: center; }
    .movil-cam-header .btn-cerrar-cam { background: transparent; border: none; color: #FFF; cursor: pointer; font-size: 0.85rem; }
    .movil-cam-video { width: 100%; flex: 1; background: #000; object-fit: cover; }
    .movil-cam-fallback { display: none; flex-direction: column; align-items: center; justify-content: center; gap: 8px; flex: 1; padding: 12px; text-align: center; background: #0B0F19; color: var(--text-muted); font-size: 0.72rem; }
    .btn-abrir-stream-ext { background: var(--accent-red); color: #FFF; border: none; border-radius: 6px; padding: 6px 12px; font-size: 0.72rem; font-weight: 700; text-decoration: none; display: inline-flex; align-items: center; gap: 6px; }
    #ruta-info-panel { position: absolute; top: 15px; left: 15px; z-index: 1000; background: rgba(17, 24, 39, 0.92); border: 1px solid var(--accent-cyan); border-radius: 8px; padding: 8px 12px; display: none; flex-direction: column; gap: 6px; max-width: 280px; }
    .ruta-info-header { display: flex; justify-content: space-between; align-items: center; font-size: 0.78rem; font-weight: 800; color: var(--accent-cyan); }
    .btn-cerrar-ruta { background: transparent; border: none; color: var(--accent-red); cursor: pointer; font-size: 0.9rem; }
    .leyenda-dias { display: flex; flex-direction: column; gap: 4px; font-size: 0.68rem; }
    .item-leyenda-dia { display: flex; align-items: center; gap: 8px; }
    .color-dot-leyenda { width: 10px; height: 10px; border-radius: 50%; }
    .cloud-badge { font-size: 0.58rem; background: rgba(16, 185, 129, 0.2); border: 1px solid var(--accent-green); color: var(--accent-green); padding: 2px 5px; border-radius: 10px; font-weight: 700; }
    @media (max-width: 600px) {
      body { flex-direction: column; height: 100dvh; }
      #map { order: 1; height: 50dvh !important; min-height: 260px; width: 100vw; flex: none; }
      #sidebar { order: 2; width: 100vw; min-width: 100vw; height: 50dvh !important; border-right: none; border-top: 2px solid var(--accent-cyan); }
      .drone-cam-container { width: 215px; height: 145px; bottom: 8px; left: 8px; }
      .movil-cam-container { width: 190px; height: 130px; bottom: 8px; right: 8px; }
    }
  </style>
</head>
<body>
  <div class="dashboard-alerta-marco" id="dashboard-alerta-marco" aria-hidden="true"></div>

  <div id="sidebar">
    <div class="header-panel" id="header-panel-wilson">
      <div class="title-row">
        <div style="display:flex; align-items:center; gap:5px;">
          <h1>Sistema ER9</h1>
          <span class="cloud-badge" id="estado-nube">V10.2 LIVE</span>
        </div>
        <div class="caja-consulta-wilson">
          <input type="text" id="input-consulta" placeholder="pregunte a wilson..." onkeydown="if(event.key==='Enter'){enviarConsultaTexto()}">
          <button class="btn-mic-wilson" id="btn-mic-wilson" onclick="toggleMicrofonoWilson()" title="micrófono wilson"><i class="fa-solid fa-microphone"></i></button>
          <button class="btn-enviar-consulta" onclick="enviarConsultaTexto()" title="enviar a wilson"><i class="fa-solid fa-paper-plane"></i></button>
          <span class="wilson-boca-abstracta" id="wilson-boca-abstracta" title="modulación de voz wilson">
            <span class="labio-linea"></span>
          </span>
          <div class="wilson-badge" id="wilson-badge-neon" onclick="audioDesbloqueado = true; if ('speechSynthesis' in window) window.speechSynthesis.resume(); forzarReporteWilson();">
            <span class="wilson-dot"></span><span>wilson</span>
            <span class="wilson-bars" aria-hidden="true"><span></span><span></span><span></span><span></span></span>
            <i class="fa-solid fa-volume-high"></i>
          </div>
        </div>
      </div>

      <div id="wilson-burbuja-box">
        <div class="burbuja-top">
          <span class="burbuja-titulo" id="burbuja-titulo">
            <i class="fa-solid fa-comment-dots"></i> burbuja wilson
            <span class="wilson-bars" aria-hidden="true"><span></span><span></span><span></span><span></span></span>
          </span>
          <div style="display:flex; gap:6px; align-items:center;">
            <button onclick="mostrarListaComandosWilson(false)" style="background: transparent; border: 1px solid rgba(196,181,253,0.45); color: #DDD6FE; border-radius: 4px; padding: 1px 6px; font-size: 0.62rem; cursor: pointer;">comandos</button>
            <button onclick="cerrarBurbujaWilson()" style="background: transparent; border: none; color: #FFF; cursor: pointer;"><i class="fa-solid fa-xmark"></i></button>
          </div>
        </div>
        <div class="burbuja-texto-vivo" id="burbuja-transcripcion">Esperando orden...</div>
        <div class="burbuja-comandos-lista" id="burbuja-comandos-contenido" style="display:none;"></div>
      </div>

      <div id="seguimiento-banner">
        <span id="seguimiento-texto"><i class="fa-solid fa-location-crosshairs"></i> Siguiendo móvil</span>
        <button class="btn-stop-seg" onclick="detenerSeguimientoMovil(true)">dejar de seguir</button>
      </div>

      <div id="alerta-banner">
        <div class="alerta-cuerpo">
          <div class="alerta-icono-campana"><i class="fa-solid fa-bell"></i></div>
          <span id="alerta-texto">alerta operativa</span>
        </div>
        <button class="btn-desactivar-alerta" onclick="silenciarAlertaActual()">desactivar</button>
      </div>

      <div class="controles-superiores-row">
        <div class="fecha-filter-box">
          <label for="input-fecha-filtro"><i class="fa-regular fa-calendar-days"></i> dia:</label>
          <input type="date" id="input-fecha-filtro" onchange="alCambiarFechaFiltro()" />
        </div>
        <button class="btn-toggle-dron-master" id="btn-master-dron" onclick="toggleConsolaDron()"><i class="fa-solid fa-helicopter"></i> dron</button>
      </div>

      <div class="drone-command-panel" id="panel-comandos-dron">
        <div class="drone-command-title">
          <span><i class="fa-solid fa-helicopter"></i> comandos dron er9</span>
          <button onclick="cerrarConsolaDron()" style="background: transparent; border: 1px solid var(--accent-drone); color: var(--accent-drone); border-radius: 4px; padding: 2px 6px; font-size: 0.6rem; cursor: pointer;">ocultar</button>
        </div>
        <div class="drone-buttons-grid">
          <button class="btn-drone-cmd" onclick="ejecutarComandoGlobalDrone('despegar y orbitar')"><i class="fa-solid fa-plane-up"></i> despegar</button>
          <button class="btn-drone-cmd" onclick="ejecutarComandoGlobalDrone('ruta perimetral')"><i class="fa-solid fa-route"></i> perimetro</button>
          <button class="btn-drone-cmd" onclick="ejecutarComandoGlobalDrone('modo seguimiento')"><i class="fa-solid fa-crosshairs"></i> seguir movil</button>
          <button class="btn-drone-cmd" onclick="ejecutarComandoGlobalDrone('retorno a base')"><i class="fa-solid fa-house-chimney"></i> rtb / aterrizar</button>
        </div>
      </div>

      <div class="stats-bar">
        <div class="stat-item"><div class="stat-val" id="total-activos" style="color: var(--accent-cyan)">0</div><div class="stat-lbl">moviles</div></div>
        <div class="stat-item"><div class="stat-val" id="total-movimiento" style="color: var(--accent-green)">0</div><div class="stat-lbl">marcha</div></div>
        <div class="stat-item"><div class="stat-val" id="total-detenidos" style="color: var(--text-muted)">0</div><div class="stat-lbl">detenidos</div></div>
      </div>

      <div style="display:flex; justify-content:space-between; align-items:center; gap:6px;">
        <button class="btn-admin-flota" id="btn-admin-flota" onclick="togglePanelAdminFlota()" title="Edición restringida a administrador">
          <i class="fa-solid fa-lock" id="icono-candado-flota"></i>
          <span id="texto-candado-flota">editar ficha</span>
        </button>
        <span style="font-size:0.6rem; color:var(--text-muted);" id="estado-rol-flota">modo auditor (lectura)</span>
      </div>

      <div id="panel-editar-moviles-flota">
        <div class="admin-flota-head">
          <span><i class="fa-solid fa-sliders"></i> ficha moviles_flota</span>
          <div style="display:flex; gap:4px;">
            <button type="button" class="btn-nuevo-flota" onclick="prepararNuevoMovilFlota()">+ nuevo</button>
            <button type="button" onclick="bloquearPanelAdminFlota(true)" style="background:transparent; border:none; color:#F87171; cursor:pointer; font-size:0.75rem;" title="Bloquear edición"><i class="fa-solid fa-lock"></i></button>
          </div>
        </div>

        <div class="admin-flota-grid">
          <div class="admin-flota-field admin-flota-full">
            <label for="sel-flota-movil">seleccionar móvil</label>
            <select id="sel-flota-movil" onchange="cargarMovilEnFormulario(this.value)"></select>
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-id">id canónico</label>
            <input type="text" id="inp-flota-id" placeholder="ej: movil4 o 24848479">
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-nombre">nombre</label>
            <input type="text" id="inp-flota-nombre" placeholder="Móvil 4 (José Catania)">
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-tel">teléfono</label>
            <input type="text" id="inp-flota-tel" placeholder="3815550221">
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-tipo">tipo vehículo</label>
            <select id="inp-flota-tipo">
              <option value="camion">camion</option>
              <option value="liviano">liviano</option>
            </select>
          </div>

          <div class="admin-flota-field admin-flota-full">
            <label for="inp-flota-link">link de transmisión (principal)</label>
            <input type="text" id="inp-flota-link" placeholder="https://... o http://...">
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-ip">ip privada (respaldo)</label>
            <input type="text" id="inp-flota-ip" placeholder="192.168.100.119:8080">
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-geo">geocerca asignada</label>
            <input type="text" id="inp-flota-geo" placeholder="Syta Administracion">
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-correo">correo</label>
            <input type="text" id="inp-flota-correo" placeholder="correo@ejemplo.com">
          </div>

          <div class="admin-flota-field">
            <label for="inp-flota-dir">dirección</label>
            <input type="text" id="inp-flota-dir" placeholder="Dirección o referencia">
          </div>

          <div class="admin-flota-field admin-flota-full">
            <label for="inp-flota-notas">notas</label>
            <input type="text" id="inp-flota-notas" placeholder="Observaciones del móvil">
          </div>
        </div>

        <div class="admin-flota-acciones">
          <button type="button" class="btn-guardar-flota" onclick="guardarFichaMovilesFlota()">
            <i class="fa-solid fa-floppy-disk"></i> guardar en supabase
          </button>
        </div>
      </div>
    </div>

    <div id="lista-moviles">
      <div style="text-align: center; color: var(--text-muted); padding: 15px; font-size: 0.8rem;">
        <i class="fa-solid fa-satellite fa-spin"></i> conectando a Supabase Cloud...
      </div>
    </div>
  </div>

  <div id="map">
    <div id="drone-cam-box" class="drone-cam-container oculto">
      <div class="drone-cam-header">
        <span id="drone-cam-titulo"><i class="fa-solid fa-video"></i> vivo - dron er9</span>
        <div style="display: flex; align-items: center; gap: 6px;">
          <span class="drone-boca-rayita" id="drone-boca-rayita" title="modulación dron"><span class="rayita"></span></span>
          <span style="font-size: 0.55rem; color: #10B981;"><i class="fa-solid fa-circle"></i> rec</span>
          <button onclick="cerrarConsolaDron()" style="background: transparent; border: none; color: #FFF; cursor: pointer;"><i class="fa-solid fa-xmark"></i></button>
        </div>
      </div>
      <div class="drone-video-wrapper">
        <canvas id="drone-sim-canvas" class="drone-cam-video" width="290" height="158"></canvas>
        <iframe id="drone-cam-iframe" class="drone-cam-video" src="" frameborder="0" allowfullscreen style="display:none;"></iframe>
        <div class="drone-hud-overlay">
          <div style="display:flex; justify-content:space-between;">
            <span id="drone-hud-modo">CAM AÉREA · HD</span>
            <span id="drone-hud-alt">ALT 85m</span>
          </div>
          <div style="display:flex; justify-content:space-between;">
            <span id="drone-hud-objetivo">ZONA OPERATIVA ER9</span>
            <span id="drone-hud-rumbo">HDG 045°</span>
          </div>
        </div>
      </div>
    </div>

    <div id="movil-cam-box" class="movil-cam-container oculto">
      <div class="movil-cam-header">
        <span id="movil-cam-titulo"><i class="fa-solid fa-video"></i> camara en vivo</span>
        <div style="display: flex; align-items: center; gap: 8px;">
          <button class="btn-cerrar-cam" onclick="cerrarCamaraMovil()"><i class="fa-solid fa-xmark"></i></button>
        </div>
      </div>
      <img id="movil-cam-video" class="movil-cam-video" src="" alt="transmision en vivo">
      <iframe id="movil-cam-iframe" class="movil-cam-video" src="" style="display:none; border:none;" allowfullscreen></iframe>
      <div id="movil-cam-fallback" class="movil-cam-fallback">
        <span>No se pudo cargar la señal directa de cámara.</span>
        <a id="btn-abrir-stream-ext" href="#" target="_blank" rel="noopener noreferrer" class="btn-abrir-stream-ext"><i class="fa-solid fa-up-right-from-square"></i> abrir enlace directo</a>
      </div>
    </div>

    <div id="ruta-info-panel">
      <div class="ruta-info-header">
        <span id="ruta-titulo-movil">recorrido trazado</span>
        <button class="btn-cerrar-ruta" onclick="limpiarRutaMapa()"><i class="fa-solid fa-xmark"></i></button>
      </div>
      <div id="ruta-leyenda-dias" class="leyenda-dias"></div>
    </div>
  </div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    const SUPABASE_URL = "https://rqqdctfvtyrdyzdavnla.supabase.co";
    const SUPABASE_ANON_KEY = "sb_publishable_lQJFWQripCajLjYJo6N_dQ_5GReo25H";
    const DRONE_STREAM_URL = "https://www.youtube.com/embed/8UBstbQjySY?autoplay=1&mute=1&loop=1&playlist=8UBstbQjySY&playsinline=1&controls=0&modestbranding=1&rel=0";
    const CLAVE_ADMIN_BUNKER = "ER9-2026";
    const TABLA_VIVOS_PRINCIPAL = "moviles_vivo";
    const TABLA_RADAR_SHEETS = "radar_sheets";
    const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    function sanitizar(texto) {
      const div = document.createElement('div');
      div.textContent = texto;
      return div.innerHTML;
    }

    function canonizarClaveFlota(texto) {
      return String(texto || "")
        .toLowerCase()
        .normalize("NFD").replace(/[\u0300-\u036f]/g, "")
        .replace(/[\s\-_]/g, "")
        .trim();
    }

    function parsearTimestampSeguro(valor) {
      if (!valor) return 0;
      if (typeof valor === "number" && !Number.isNaN(valor)) return valor;
      const str = String(valor).trim();
      const isoTry = Date.parse(str);
      if (!Number.isNaN(isoTry)) return isoTry;

      const matchLatam = str.match(/^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})(?:\s+(\d{1,2}):(\d{2})(?::(\d{2}))?)?/);
      if (matchLatam) {
        const d = parseInt(matchLatam[1], 10);
        const m = parseInt(matchLatam[2], 10) - 1;
        const y = parseInt(matchLatam[3], 10);
        const hh = parseInt(matchLatam[4] || "0", 10);
        const mm = parseInt(matchLatam[5] || "0", 10);
        const ss = parseInt(matchLatam[6] || "0", 10);
        const t = new Date(y, m, d, hh, mm, ss).getTime();
        if (!Number.isNaN(t)) return t;
      }
      return 0;
    }

    function esRegistroMasReciente(nuevo, actual) {
      if (!actual) return true;
      const tNuevo = parsearTimestampSeguro(nuevo.ultimo_registro);
      const tActual = parsearTimestampSeguro(actual.ultimo_registro);

      if (tNuevo > 0 && tActual > 0) {
        if (tNuevo !== tActual) return tNuevo > tActual;
      } else if (tNuevo > 0 && tActual === 0) {
        return true;
      } else if (tNuevo === 0 && tActual > 0) {
        return false;
      }

      const idNuevo = Number(nuevo._rowId ?? nuevo.id ?? 0);
      const idActual = Number(actual._rowId ?? actual.id ?? 0);
      if (!Number.isNaN(idNuevo) && !Number.isNaN(idActual) && idNuevo !== idActual) {
        return idNuevo > idActual;
      }
      return true;
    }

    const USUARIO_DEMO = "Gustavo Fabián";
    const capaDia = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19 });
    const capaNoche = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19, className: 'mapa-modo-noche' });
    const capaSatelite = L.tileLayer('https://mt1.google.com/vt/lyrs=y&x={x}&y={y}&z={z}', { maxZoom: 20, subdomains: ['mt0', 'mt1', 'mt2', 'mt3'] });

    const map = L.map('map', { zoomControl: false, layers: [capaSatelite], preferCanvas: true }).setView([-26.80, -65.08], 11);
    L.control.zoom({ position: 'topright' }).addTo(map);
    L.control.layers({ "satelital": capaSatelite, "dia": capaDia, "noche": capaNoche }, null, { position: 'topright', collapsed: true }).addTo(map);

    const sidebarEl = document.getElementById('sidebar');
    const listaMovilesEl = document.getElementById('lista-moviles');
    if (sidebarEl) { L.DomEvent.disableClickPropagation(sidebarEl); L.DomEvent.disableScrollPropagation(sidebarEl); }
    if (listaMovilesEl) { L.DomEvent.disableClickPropagation(listaMovilesEl); L.DomEvent.disableScrollPropagation(listaMovilesEl); }

    [250, 800].forEach(ms => setTimeout(() => map.invalidateSize(), ms));
    window.addEventListener('resize', () => map.invalidateSize());

    const marcadores = {};
    let flotaTabMap = {}, ultimosVivosRaw = [];
    let flotaActual = [], alertasActuales = [], geocercasActuales = [];
    let capaGeocercas = null, estadosPreviosMoviles = {}, ultimoAvisoEstadoTs = {}, primeraVez = true;
    let movilEnfocadoId = null, movilSeguimientoId = null, capaRutaActual = null, movilRutaActiva = null;
    let idAlertaActiva = null, escuchandoAhora = false, ordenEjecutadaEnTurno = false, wilsonHablando = false;
    let droneAnimFrame = null, droneAngulo = 0, reconocimientoVoz = null;
    let audioCtxWilson = null, adminFlotaDesbloqueado = false, timerRefrescoRespaldo = null;
    let _timerSilencioVoz = null, _timerTopeVoz = null, _ultimoTextoVoz = "";
    window.locucionActual = null;

    function actualizarEstadoConexionNube(texto, tipo = "ok") {
      const badge = document.getElementById('estado-nube');
      if (!badge) return;
      badge.innerText = texto;
      if (tipo === "error") {
        badge.style.background = "rgba(239, 68, 68, 0.2)";
        badge.style.borderColor = "#EF4444";
        badge.style.color = "#FCA5A5";
      } else if (tipo === "warn") {
        badge.style.background = "rgba(245, 158, 11, 0.2)";
        badge.style.borderColor = "#F59E0B";
        badge.style.color = "#FCD34D";
      } else {
        badge.style.background = "rgba(16, 185, 129, 0.2)";
        badge.style.borderColor = "#10B981";
        badge.style.color = "#10B981";
      }
    }

    function setMarcoAlertaDashboard(activa) {
      document.body.classList.toggle('alerta-marco-activa', Boolean(activa));
    }

    function setEstadoNeonWilson(activo) {
      wilsonHablando = Boolean(activo);
      document.body.classList.toggle('wilson-hablando-activo', wilsonHablando);
      document.getElementById('wilson-badge-neon')?.classList.toggle('hablando-neon', wilsonHablando);
      document.getElementById('wilson-burbuja-box')?.classList.toggle('hablando-neon', wilsonHablando);
      document.getElementById('header-panel-wilson')?.classList.toggle('wilson-hablando-panel', wilsonHablando);
      document.getElementById('drone-cam-box')?.classList.toggle('boca-activa', wilsonHablando);
    }

    function actualizarEstadoVisualAdminFlota() {
      const panel = document.getElementById("panel-editar-moviles-flota");
      const btn = document.getElementById("btn-admin-flota");
      const icono = document.getElementById("icono-candado-flota");
      const texto = document.getElementById("texto-candado-flota");
      const rolTxt = document.getElementById("estado-rol-flota");

      if (panel) panel.classList.toggle("visible", adminFlotaDesbloqueado);
      if (btn) btn.classList.toggle("desbloqueado", adminFlotaDesbloqueado);
      if (icono) icono.className = adminFlotaDesbloqueado ? "fa-solid fa-lock-open" : "fa-solid fa-lock";
      if (texto) texto.innerText = adminFlotaDesbloqueado ? "admin activo" : "editar ficha";
      if (rolTxt) rolTxt.innerText = adminFlotaDesbloqueado ? "edición habilitada" : "modo auditor (lectura)";
    }

    function bloquearPanelAdminFlota(conVoz = false) {
      adminFlotaDesbloqueado = false;
      actualizarEstadoVisualAdminFlota();
      if (conVoz) hablarWilson("Panel de edición bloqueado. Solo lectura activa, socio.");
    }

    function togglePanelAdminFlota() {
      if (adminFlotaDesbloqueado) {
        bloquearPanelAdminFlota(true);
        return;
      }
      const claveIngresada = window.prompt("Ingresá tu clave de administrador para editar móviles:");
      if (!claveIngresada || claveIngresada.trim() !== CLAVE_ADMIN_BUNKER) {
        hablarWilson("Clave incorrecta. El auditor solo tiene permiso de lectura, socio.");
        return;
      }
      adminFlotaDesbloqueado = true;
      actualizarEstadoVisualAdminFlota();
      poblarSelectorFlotaAdmin(movilEnfocadoId || "");
      hablarWilson("Modo administrador habilitado. Ya podés editar los datos del móvil, socio.");
    }

    function poblarSelectorFlotaAdmin(idSeleccionado = "") {
      const sel = document.getElementById("sel-flota-movil");
      if (!sel) return;

      const vistos = new Map();
      Object.values(flotaTabMap).forEach(fila => {
        const k = fila?.id_canonico || fila?.id_movil;
        if (fila && k && !vistos.has(k)) {
          vistos.set(k, Object.assign({ id_canonico: k }, fila));
        }
      });
      flotaActual.forEach(m => {
        if (m && m.id && !vistos.has(m.id)) {
          vistos.set(m.id, {
            id_canonico: m.id,
            nombre: m.nombre,
            telefono: m.telefono,
            link_trasmision: m.link_trasmision || "",
            ip_privada: m.ip || "",
            correo_movil: m.correo || "",
            direccion: m.direccion || "",
            tipo_vehiculo: m.tipo_vehiculo || "camion",
            geocerca_asignada: m.zona_actual || "",
            notas: m.notas || ""
          });
        }
      });

      const lista = Array.from(vistos.values());
      sel.innerHTML = lista.map(item =>
        '<option value="' + sanitizar(item.id_canonico) + '">' +
        sanitizar(item.nombre || item.id_canonico) + ' (' + sanitizar(item.id_canonico) + ')' +
        '</option>'
      ).join("");

      const targetId = idSeleccionado || (lista[0] ? lista[0].id_canonico : "");
      if (targetId) {
        sel.value = targetId;
        cargarMovilEnFormulario(targetId);
      }
    }

    function cargarMovilEnFormulario(idCanon) {
      const clave = canonizarClaveFlota(idCanon);
      const filaTab = flotaTabMap[clave];
      const movActual = flotaActual.find(m => m.id === idCanon || canonizarClaveFlota(m.id) === clave);
      const src = filaTab || movActual || {};

      document.getElementById("inp-flota-id").value = src.id_canonico || src.id_movil || src.id || idCanon || "";
      document.getElementById("inp-flota-nombre").value = src.nombre || "";
      document.getElementById("inp-flota-tel").value = src.telefono || "";
      document.getElementById("inp-flota-tipo").value = (src.tipo_vehiculo === "liviano") ? "liviano" : "camion";
      document.getElementById("inp-flota-link").value = src.link_trasmision || "";
      document.getElementById("inp-flota-ip").value = src.ip_privada || src.ip || "";
      document.getElementById("inp-flota-geo").value = src.geocerca_asignada || src.zona_actual || "";
      document.getElementById("inp-flota-correo").value = src.correo_movil || src.correo || "";
      document.getElementById("inp-flota-dir").value = src.direccion || "";
      document.getElementById("inp-flota-notas").value = src.notas || "";
    }

    function prepararNuevoMovilFlota() {
      if (!adminFlotaDesbloqueado) return;
      document.getElementById("inp-flota-id").value = "";
      document.getElementById("inp-flota-nombre").value = "";
      document.getElementById("inp-flota-tel").value = "";
      document.getElementById("inp-flota-tipo").value = "camion";
      document.getElementById("inp-flota-link").value = "";
      document.getElementById("inp-flota-ip").value = "";
      document.getElementById("inp-flota-geo").value = "";
      document.getElementById("inp-flota-correo").value = "";
      document.getElementById("inp-flota-dir").value = "";
      document.getElementById("inp-flota-notas").value = "";
      document.getElementById("inp-flota-id").focus();
    }

    async function guardarFichaMovilesFlota() {
      if (!adminFlotaDesbloqueado) {
        hablarWilson("Tenés que activar el modo administrador primero, socio.");
        return;
      }

      const idRaw = document.getElementById("inp-flota-id").value.trim();
      const nombre = document.getElementById("inp-flota-nombre").value.trim();
      const idCanon = canonizarClaveFlota(idRaw || nombre);

      if (!idCanon || !nombre) {
        hablarWilson("Completá al menos el ID y el nombre del móvil antes de guardar, socio.");
        return;
      }

      const registro = {
        id_canonico: idCanon,
        id_movil_raw: idRaw || idCanon,
        nombre: nombre,
        telefono: document.getElementById("inp-flota-tel").value.trim().replace(/\.0$/, ""),
        tipo_vehiculo: document.getElementById("inp-flota-tipo").value || "camion",
        link_trasmision: document.getElementById("inp-flota-link").value.trim(),
        ip_privada: document.getElementById("inp-flota-ip").value.trim(),
        geocerca_asignada: document.getElementById("inp-flota-geo").value.trim(),
        correo_movil: document.getElementById("inp-flota-correo").value.trim(),
        direccion: document.getElementById("inp-flota-dir").value.trim(),
        notas: document.getElementById("inp-flota-notas").value.trim(),
        actualizado_en: new Date().toISOString()
      };

      const { error } = await sb
        .from("moviles_flota")
        .upsert(registro, { onConflict: "id_canonico" });

      if (error) {
        actualizarEstadoConexionNube("ERROR GUARDAR", "error");
        hablarWilson("No pude guardar en moviles_flota. Revisá los permisos o RLS de escritura en Supabase, socio.");
        return;
      }

      flotaTabMap[canonizarClaveFlota(registro.id_canonico)] = registro;
      flotaTabMap[canonizarClaveFlota(registro.id_movil_raw)] = registro;
      flotaTabMap[canonizarClaveFlota(registro.nombre)] = registro;

      if (ultimosVivosRaw.length > 0) {
        renderizarFlota(ultimosVivosRaw);
      }
      poblarSelectorFlotaAdmin(registro.id_canonico);
      actualizarEstadoConexionNube("V10.2 LIVE ●", "ok");
      hablarWilson("Ficha de " + registro.nombre + " guardada en Supabase, socio.");
    }

    const LISTA_COMANDOS_VOZ = [
      { cat: "1. flota y reporte", ej: "\"resumen\" / \"reporte\" / \"ver todos\" / \"toda la flota\"" },
      { cat: "2. novedades y alertas", ej: "\"novedades\" / \"alertas\" / \"resumen de alertas\"" },
      { cat: "3. ubicar y hora", ej: "\"movil 4\" / \"ultimo registro movil 8\" / \"hora movil 4\"" },
      { cat: "4. seguir sin dron", ej: "\"seguir movil 5\" / \"seguid al movil 4\" / \"dejar de seguir\"" },
      { cat: "5. telemetria y ficha", ej: "\"combustible movil 5\" / \"bateria movil 4\" / \"kilometros hoy\" / \"ficha movil 4\" / \"telefono movil 4\"" },
      { cat: "6. rutas y limpieza", ej: "\"ruta movil 4\" / \"recorrido movil 5\" / \"ruta movil 4 ayer\" / \"limpiar mapa\"" },
      { cat: "7. geocercas / zonas", ej: "\"mostrar geocercas\" / \"ver zonas\" / \"editar geocerca 1 a 500 metros\" / \"limpiar geocerca\"" },
      { cat: "8. camaras y calle", ej: "\"camara movil 4\" / \"cerrar camara\" / \"vista de calle movil 4\"" },
      { cat: "9. dron er9", ej: "\"despegar dron\" / \"dron movil 5\" / \"ruta perimetral\" / \"aterrizar dron\" / \"rtb\"" },
      { cat: "10. contacto y ayuda", ej: "\"mandar whatsapp movil 4\" / \"lista de comandos\" / \"cerrar burbuja\"" }
    ];

    const COMANDOS_ALIAS = {
      cerrarBurbuja: ["cerrar comando", "ocultar comando", "cerrar burbuja", "ocultar burbuja", "cerrar ayuda", "chau burbuja"],
      listarComandos: ["lista de comando", "lista comando", "comandos de voz", "que comandos", "ayuda wilson", "comandos disponibles", "mostrar comandos", "ver comandos"],
      dejarSeguir: ["dejar de seguir", "parar seguimiento", "frenar seguimiento", "no seguir", "cancelar seguimiento", "soltar movil", "soltar unidad"],
      limpiarGeocerca: ["limpiar geocerca", "ocultar geocerca", "quitar geocerca", "borrar geocerca", "sacar geocerca", "limpiar zonas", "ocultar zonas", "borrar zonas"],
      editarGeocerca: ["editar geocerca", "modificar geocerca", "cambiar geocerca", "ajustar geocerca", "radio geocerca", "poner geocerca", "editar zona", "cambiar zona", "ajustar zona"],
      verGeocerca: ["mostrar geocerca", "geocerca", "geocercas", "ver geocercas", "ver zonas", "mostrar zonas", "zona", "zonas", "zonas operativas", "predios", "predio"],
      aterrizarDron: ["aterrizar", "cerrar dron", "rtb", "retorno a base", "volver a base", "bajar dron", "apagar dron", "ocultar dron"],
      desplegarDron: ["dron", "drone", "despegar", "orbitar", "perimetro", "perimetral", "vigilar con dron", "camara del dron", "video del dron"],
      cerrarCamara: ["cerrar camara", "cerrar video", "apagar camara", "ocultar camara", "cortar camara", "cerrar vivo"],
      limpiarMapa: ["limpiar mapa", "sacar ruta", "borrar ruta", "limpiar pantalla", "despejar mapa", "resetear mapa", "limpiar todo"],
      resumenFlota: ["resumen", "reporte", "novedad", "novedades", "alerta", "alertas", "estado general", "parte", "situacion", "como estamos"],
      verTodos: ["ver todos", "toda la flota", "flota completa", "encuadrar", "centrar flota", "mapa general", "todos los moviles", "todos los camiones"],
      seguirMovil: ["seguir", "seguid", "acompanar", "rastrear", "perseguir", "enganchar"],
      kilometros: ["kilometro", "kilometros", "km", "recorrido total", "cuantos km", "odometro"],
      telefono: ["telefono", "celular", "llamar", "numero", "contacto", "linea"],
      horaRegistro: ["ultimo", "ultima", "hora", "conexion", "registro", "reporto", "senal", "cuando fue"],
      rutaMovil: ["ruta", "recorrido", "historial", "trayecto", "camino", "por donde anduvo", "donde estuvo"],
      camaraMovil: ["camara", "video", "vivo", "stream", "filmar", "ver camara"],
      combustible: ["combustible", "nafta", "gasoil", "diesel", "tanque", "litros"],
      bateria: ["bateria", "carga", "cargando", "enchufado", "pila", "voltaje"],
      fichaCompleta: ["informe", "detalle", "ficha", "todo", "datos", "perfil", "estado completo"],
      whatsapp: ["whatsapp", "mensaje", "mandar wsp", "enviar ubicacion", "compartir ubicacion", "pasar ubicacion"],
      calle: ["calle", "street", "street view", "panorama", "vista de calle", "esquina"]
    };

    function tieneAlgunComando(tLow, listaClaves) {
      return listaClaves.some(k => tLow.includes(k));
    }

    function abrirBurbujaTranscripcion(texto, mostrarComandos = false) {
      const box = document.getElementById('wilson-burbuja-box');
      const live = document.getElementById('burbuja-transcripcion');
      const cmdBox = document.getElementById('burbuja-comandos-contenido');
      if (box) box.classList.add('visible');
      if (live && texto !== undefined) live.innerText = texto;
      if (cmdBox && mostrarComandos) {
        cmdBox.innerHTML = LISTA_COMANDOS_VOZ.map(c => '<div class="burbuja-cmd-item"><b>' + sanitizar(c.cat) + ':</b> ' + sanitizar(c.ej) + '</div>').join('');
        cmdBox.style.display = 'flex';
      }
    }

    function mostrarListaComandosWilson(conVoz = true) {
      abrirBurbujaTranscripcion(undefined, true);
      if (conVoz) hablarWilson("Te muestro la lista completa de comandos disponibles en la burbuja, socio.");
    }

    function cerrarBurbujaWilson() {
      const box = document.getElementById('wilson-burbuja-box');
      const cmdBox = document.getElementById('burbuja-comandos-contenido');
      if (cmdBox) cmdBox.style.display = 'none';
      if (box) box.classList.remove('visible');
    }

    function activarSeguimientoMovil(m) {
      if (!m) return;
      movilSeguimientoId = m.id;
      movilEnfocadoId = m.id;
      const banner = document.getElementById('seguimiento-banner');
      const txt = document.getElementById('seguimiento-texto');
      if (banner) banner.classList.add('visible');
      if (txt) txt.innerHTML = '<i class="fa-solid fa-location-crosshairs"></i> Siguiendo ' + sanitizar(m.nombre) + ' (sin dron)';
      document.querySelectorAll('.card-movil').forEach(c => c.classList.remove('siguiendo', 'selected'));
      const card = document.getElementById('card-' + m.id);
      if (card) card.classList.add('siguiendo', 'selected');
      if (coordenadaValidaRegional(m.lat, m.lng)) {
        map.panTo([m.lat, m.lng], { animate: false });
      }
      hablarWilson("Siguiendo al " + m.nombre + " en el mapa sin desplegar el dron, socio.");
    }

    function detenerSeguimientoMovil(conVoz = true) {
      movilSeguimientoId = null;
      const banner = document.getElementById('seguimiento-banner');
      if (banner) banner.classList.remove('visible');
      document.querySelectorAll('.card-movil').forEach(c => c.classList.remove('siguiendo'));
      if (conVoz) hablarWilson("Seguimiento de móvil detenido, socio.");
    }

    document.getElementById('input-fecha-filtro').value = new Date().toLocaleDateString('en-CA');
    function alCambiarFechaFiltro() { if (movilRutaActiva) cargarRutaMovil(movilRutaActiva.id, movilRutaActiva.nombre); }

    function normalizarUrlEmbedDron(urlCruda) {
      const raw = String(urlCruda || "").trim();
      if (!raw) return "";
      const watchMatch = raw.match(/(?:youtube\.com\/watch\?v=|youtu\.be\/)([A-Za-z0-9_-]{6,})/);
      if (watchMatch && watchMatch[1]) {
        const idVid = watchMatch[1];
        return `https://www.youtube.com/embed/${idVid}?autoplay=1&mute=1&loop=1&playlist=${idVid}&playsinline=1&controls=0&modestbranding=1&rel=0`;
      }
      return raw;
    }

    function dibujarSimuladorDron() {
      const canvas = document.getElementById('drone-sim-canvas');
      if (!canvas || document.getElementById('drone-cam-box')?.classList.contains('oculto')) {
        droneAnimFrame = null;
        return;
      }
      const ctx = canvas.getContext('2d');
      if (!ctx) return;

      droneAngulo = (droneAngulo + 0.04) % (Math.PI * 2);
      const w = canvas.width, h = canvas.height;
      const cx = w / 2 + Math.cos(droneAngulo) * 28;
      const cy = h / 2 + Math.sin(droneAngulo) * 18;

      ctx.fillStyle = '#07111e';
      ctx.fillRect(0, 0, w, h);

      ctx.strokeStyle = 'rgba(6, 182, 212, 0.16)';
      ctx.lineWidth = 1;
      for (let x = 0; x < w; x += 26) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke(); }
      for (let y = 0; y < h; y += 26) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke(); }

      ctx.strokeStyle = 'rgba(245, 158, 11, 0.35)';
      ctx.beginPath(); ctx.arc(cx, cy, 34, 0, Math.PI * 2); ctx.stroke();
      ctx.beginPath(); ctx.arc(cx, cy, 16, 0, Math.PI * 2); ctx.stroke();

      ctx.strokeStyle = '#F59E0B';
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      ctx.moveTo(cx - 10, cy); ctx.lineTo(cx + 10, cy);
      ctx.moveTo(cx, cy - 10); ctx.lineTo(cx, cy + 10);
      ctx.stroke();

      ctx.fillStyle = '#10B981';
      ctx.beginPath(); ctx.arc(cx, cy, 3.5, 0, Math.PI * 2); ctx.fill();

      const altTxt = document.getElementById('drone-hud-alt');
      const rumboTxt = document.getElementById('drone-hud-rumbo');
      if (altTxt) altTxt.innerText = 'ALT ' + (78 + Math.round(Math.sin(droneAngulo * 2) * 12)) + 'm';
      if (rumboTxt) rumboTxt.innerText = 'HDG ' + String(Math.round((droneAngulo * 180) / Math.PI) % 360).padStart(3, '0') + '°';

      droneAnimFrame = requestAnimationFrame(dibujarSimuladorDron);
    }

    function abrirConsolaDron(modo = "PATRULLA AÉREA", objetivo = "ZONA OPERATIVA ER9") {
      document.getElementById('panel-comandos-dron')?.classList.add('visible');
      document.getElementById('btn-master-dron')?.classList.add('activo');

      const box = document.getElementById('drone-cam-box');
      const iframe = document.getElementById('drone-cam-iframe');
      const canvas = document.getElementById('drone-sim-canvas');
      const titulo = document.getElementById('drone-cam-titulo');
      const hudModo = document.getElementById('drone-hud-modo');
      const hudObj = document.getElementById('drone-hud-objetivo');

      if (titulo) titulo.innerHTML = '<i class="fa-solid fa-video"></i> vivo - dron er9 (' + sanitizar(modo) + ')';
      if (hudModo) hudModo.innerText = modo;
      if (hudObj) hudObj.innerText = objetivo;
      if (box) box.classList.remove('oculto');

      const feed = normalizarUrlEmbedDron(DRONE_STREAM_URL);
      if (feed) {
        if (canvas) canvas.style.display = 'none';
        if (iframe) {
          iframe.style.display = 'block';
          if (iframe.src !== feed) iframe.src = feed;
        }
        if (droneAnimFrame) { cancelAnimationFrame(droneAnimFrame); droneAnimFrame = null; }
      } else {
        if (iframe) { iframe.style.display = 'none'; iframe.src = ""; }
        if (canvas) canvas.style.display = 'block';
        if (!droneAnimFrame) droneAnimFrame = requestAnimationFrame(dibujarSimuladorDron);
      }
    }

    function cerrarConsolaDron() {
      document.getElementById('panel-comandos-dron')?.classList.remove('visible');
      document.getElementById('btn-master-dron')?.classList.remove('activo');
      const box = document.getElementById('drone-cam-box');
      const iframe = document.getElementById('drone-cam-iframe');
      if (iframe) { iframe.src = ""; iframe.style.display = 'none'; }
      if (box) box.classList.add('oculto');
      if (droneAnimFrame) { cancelAnimationFrame(droneAnimFrame); droneAnimFrame = null; }
    }

    function toggleConsolaDron() {
      const p = document.getElementById('panel-comandos-dron');
      (p && p.classList.contains('visible')) ? cerrarConsolaDron() : abrirConsolaDron("PATRULLA AÉREA", "ZONA OPERATIVA ER9");
    }

    function normalizarUrlCamara(destino) {
      let raw = String(destino || "").trim();
      if (!raw) return "";
      if (!/^https?:\/\//i.test(raw)) {
        raw = "http://" + raw;
      }
      try {
        const u = new URL(raw);
        if (!u.pathname || u.pathname === "/") {
          u.pathname = "/video";
        }
        return u.toString();
      } catch (e) {
        return raw.endsWith("/video") ? raw : (raw.replace(/\/+$/, "") + "/video");
      }
    }

    function abrirCamaraMovil(nombre, destino) {
      const urlVideo = String(destino || "").trim();
      if (
        !urlVideo ||
        urlVideo === "undefined" ||
        urlVideo.toLowerCase().includes("transmision en vivo") ||
        urlVideo.toLowerCase().includes("transmisión en vivo")
      ) {
        hablarWilson("El móvil " + nombre + " no tiene cámara directa configurada, socio.");
        return;
      }

      const urlFinal = normalizarUrlCamara(urlVideo);
      const cajaCam = document.getElementById('movil-cam-box');
      const imgVideo = document.getElementById('movil-cam-video');
      const iframeVideo = document.getElementById('movil-cam-iframe');
      const fallbackBox = document.getElementById('movil-cam-fallback');
      const linkExt = document.getElementById('btn-abrir-stream-ext');
      const titulo = document.getElementById('movil-cam-titulo');

      titulo.innerHTML = '<i class="fa-solid fa-video"></i> vivo: ' + sanitizar(nombre);
      linkExt.href = urlFinal;
      fallbackBox.style.display = 'none';

      const esHttpEnHttps = (window.location.protocol === "https:" && /^http:\/\//i.test(urlFinal));
      if (esHttpEnHttps) {
        imgVideo.style.display = 'none';
        imgVideo.src = "";
        iframeVideo.style.display = 'none';
        iframeVideo.src = "";
        fallbackBox.innerHTML =
          '<span>Cámara HTTP bloqueada dentro de HTTPS:<br><b>' + sanitizar(urlFinal) + '</b></span>' +
          '<a href="' + sanitizar(urlFinal) + '" target="_blank" rel="noopener noreferrer" class="btn-abrir-stream-ext"><i class="fa-solid fa-up-right-from-square"></i> abrir en pestaña</a>';
        fallbackBox.style.display = 'flex';
        cajaCam.classList.remove('oculto');
        hablarWilson("La cámara del " + nombre + " está en HTTP, socio. Tocá abrir en pestaña.");
        return;
      }

      iframeVideo.style.display = 'none';
      iframeVideo.src = "";
      imgVideo.style.display = 'block';
      imgVideo.onerror = () => {
        imgVideo.style.display = 'none';
        fallbackBox.innerHTML =
          '<span>No cargó el stream en el visor:<br><b>' + sanitizar(urlFinal) + '</b></span>' +
          '<a href="' + sanitizar(urlFinal) + '" target="_blank" rel="noopener noreferrer" class="btn-abrir-stream-ext"><i class="fa-solid fa-up-right-from-square"></i> abrir en pestaña</a>';
        fallbackBox.style.display = 'flex';
      };
      imgVideo.src = urlFinal;

      cajaCam.classList.remove('oculto');
      hablarWilson("Abriendo cámara del " + nombre + ", socio.");
    }

    function cerrarCamaraMovil() {
      const cajaCam = document.getElementById('movil-cam-box');
      const imgVideo = document.getElementById('movil-cam-video');
      const iframeVideo = document.getElementById('movil-cam-iframe');
      const fallbackBox = document.getElementById('movil-cam-fallback');
      imgVideo.onerror = null; imgVideo.src = ""; imgVideo.style.display = 'block';
      iframeVideo.src = ""; iframeVideo.style.display = 'none';
      fallbackBox.style.display = 'none';
      cajaCam.classList.add('oculto');
      hablarWilson("Cámara cerrada, socio.");
    }

    function reproducirBeepWilson(tipo = "inicio") {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        if (!audioCtxWilson) audioCtxWilson = new AudioCtx();
        if (audioCtxWilson.state === "suspended") {
          audioCtxWilson.resume();
        }

        const osc = audioCtxWilson.createOscillator();
        const gain = audioCtxWilson.createGain();
        osc.type = "sine";

        const ahora = audioCtxWilson.currentTime;
        if (tipo === "inicio") {
          osc.frequency.setValueAtTime(660, ahora);
          osc.frequency.exponentialRampToValueAtTime(990, ahora + 0.11);
        } else {
          osc.frequency.setValueAtTime(880, ahora);
          osc.frequency.exponentialRampToValueAtTime(440, ahora + 0.13);
        }

        gain.gain.setValueAtTime(0.08, ahora);
        gain.gain.exponentialRampToValueAtTime(0.001, ahora + 0.14);

        osc.connect(gain);
        gain.connect(audioCtxWilson.destination);
        osc.start(ahora);
        osc.stop(ahora + 0.15);
      } catch (e) {}
    }

    let audioDesbloqueado = false, vozArgentinaElegida = null, _sesionHablaWilson = 0;

    function esVozEspana(voz) {
      if (!voz) return false;
      const lang = String(voz.lang || "").toLowerCase().replace('_', '-');
      const nombre = String(voz.name || "").toLowerCase();
      return lang === 'es-es' || lang.startsWith('es-es') || nombre.includes('spain') || nombre.includes('españa') || nombre.includes('castellano');
    }

    function seleccionarMejorVozArgentina(lista) {
      if (!Array.isArray(lista) || lista.length === 0) return null;
      const sinEspana = lista.filter(v => !esVozEspana(v));
      const pool = sinEspana.length > 0 ? sinEspana : lista;
      const esVozMujer = (v) => /elena|sabina|paulina|monica|laura|helena|sofia|valentina|camila|female|mujer|woman/i.test(String(v.name || ""));
      const esVozVaron = (v) => /tomas|tomás|pablo|raul|raúl|alvaro|álvaro|jorge|carlos|diego|mateo|male|hombre|varon|varón/i.test(String(v.name || ""));

      const arVarones = pool.filter(v => {
        const l = String(v.lang || "").toLowerCase().replace('_', '-');
        return (l === 'es-ar' || l.startsWith('es-ar')) && !esVozMujer(v);
      });
      if (arVarones.length > 0) return arVarones.find(v => esVozVaron(v)) || arVarones[0];

      const esAr = pool.filter(v => String(v.lang || "").toLowerCase().replace('_', '-').startsWith('es-ar'));
      if (esAr.length > 0) return esAr[0];

      const latinoNoEs = pool.filter(v => {
        const l = String(v.lang || "").toLowerCase().replace('_', '-');
        return l.startsWith('es') && !esVozEspana(v);
      });
      if (latinoNoEs.length > 0) return latinoNoEs.find(v => esVozVaron(v) && !esVozMujer(v)) || latinoNoEs[0];
      return null;
    }

    function cargarVocesDisponibles() {
      if ('speechSynthesis' in window) {
        const lista = window.speechSynthesis.getVoices();
        if (lista && lista.length > 0) vozArgentinaElegida = seleccionarMejorVozArgentina(lista);
      }
    }
    if ('speechSynthesis' in window) {
      cargarVocesDisponibles();
      window.speechSynthesis.onvoiceschanged = cargarVocesDisponibles;
    }

    document.addEventListener('pointerdown', () => {
      audioDesbloqueado = true;
      if ('speechSynthesis' in window) {
        try { window.speechSynthesis.resume(); } catch (e) {}
      }
    }, { passive: true });

    function trocearRelatoWilson(texto) {
      const limpio = String(texto || "").trim();
      if (limpio.length <= 180) return [limpio];
      const partes = limpio.match(/[^.!?]+[.!?]+|[^.!?]+$/g) || [limpio];
      const chunks = [];
      for (const p of partes) {
        const t = p.trim();
        if (!t) continue;
        if (t.length <= 180) chunks.push(t);
        else t.split(/,\s*/).forEach(sub => { const s = sub.trim(); if (s) chunks.push(s); });
      }
      return chunks.length > 0 ? chunks : [limpio];
    }

    function hablarWilson(textoOriginal, esAlertaEstado = false) {
      const textoLimpio = String(textoOriginal || "").replace(/[{}"'\n\r\[\]]/g, " ").trim();
      if (!textoLimpio) return;

      if (!('speechSynthesis' in window)) {
        setEstadoNeonWilson(true);
        setTimeout(() => setEstadoNeonWilson(false), 1200);
        return;
      }
      if (esAlertaEstado && window.speechSynthesis.speaking) return;

      _sesionHablaWilson += 1;
      const miSesion = _sesionHablaWilson;

      if (!vozArgentinaElegida) cargarVocesDisponibles();
      try {
        if (window.speechSynthesis.paused) window.speechSynthesis.resume();
        if (window.speechSynthesis.speaking || window.speechSynthesis.pending) {
          window.speechSynthesis.cancel();
        }
      } catch (e) {}

      const fragmentos = trocearRelatoWilson(textoLimpio);
      setEstadoNeonWilson(true);

      fragmentos.forEach((frag, idx) => {
        const utter = new SpeechSynthesisUtterance(frag);
        utter.lang = (vozArgentinaElegida && !esVozEspana(vozArgentinaElegida)) ? vozArgentinaElegida.lang : 'es-AR';
        utter.rate = 1.12;
        utter.pitch = 0.96;
        if (vozArgentinaElegida && !esVozEspana(vozArgentinaElegida)) utter.voice = vozArgentinaElegida;

        if (idx === fragmentos.length - 1) {
          utter.onend = () => { if (miSesion === _sesionHablaWilson) setEstadoNeonWilson(false); };
        }
        utter.onerror = () => { if (miSesion === _sesionHablaWilson) setEstadoNeonWilson(false); };

        window.locucionActual = utter;
        window.speechSynthesis.speak(utter);
      });
    }

    function _limpiarTimersVoz() {
      if (_timerSilencioVoz) { clearTimeout(_timerSilencioVoz); _timerSilencioVoz = null; }
      if (_timerTopeVoz) { clearTimeout(_timerTopeVoz); _timerTopeVoz = null; }
    }

    function _ejecutarVozYa(rec, textoForzado) {
      const frase = String(textoForzado || _ultimoTextoVoz || "").trim();
      if (!frase || ordenEjecutadaEnTurno) return;
      ordenEjecutadaEnTurno = true;
      _limpiarTimersVoz();

      const input = document.getElementById('input-consulta');
      if (input) input.value = frase;
      abrirBurbujaTranscripcion(frase, false);

      try { if (rec) rec.stop(); } catch (e) {}
      enviarConsultaTexto();
    }

    function inicializarReconocimientoVoz() {
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SpeechRecognition) {
        abrirBurbujaTranscripcion("Este navegador no soporta reconocimiento de voz.", false);
        return null;
      }

      const rec = new SpeechRecognition();
      rec.lang = 'es-AR';
      rec.continuous = false;
      rec.interimResults = true;
      rec.maxAlternatives = 1;

      rec.onstart = () => {
        escuchandoAhora = true;
        ordenEjecutadaEnTurno = false;
        _ultimoTextoVoz = "";
        _limpiarTimersVoz();
        reproducirBeepWilson("inicio");
        document.getElementById('btn-mic-wilson')?.classList.add('escuchando');
        const input = document.getElementById('input-consulta');
        if (input) { input.value = ''; input.placeholder = "hablá ahora, socio..."; }
        abrirBurbujaTranscripcion("Escuchando... hablá ahora, socio.", false);

        _timerTopeVoz = setTimeout(() => {
          if (escuchandoAhora && !ordenEjecutadaEnTurno) {
            if (_ultimoTextoVoz.trim().length > 1) {
              _ejecutarVozYa(rec, _ultimoTextoVoz);
            } else {
              try { rec.stop(); } catch (e) {}
            }
          }
        }, 4000);
      };

      rec.onresult = (event) => {
        if (ordenEjecutadaEnTurno) return;
        let parcial = "";
        let finalTexto = "";

        for (let i = event.resultIndex; i < event.results.length; i++) {
          const res = event.results[i];
          const t = String(res[0]?.transcript || "").trim();
          if (!t) continue;
          if (res.isFinal) finalTexto += (finalTexto ? " " : "") + t;
          else parcial += (parcial ? " " : "") + t;
        }

        const visible = (finalTexto || parcial).trim();
        if (visible) {
          _ultimoTextoVoz = visible;
          const input = document.getElementById('input-consulta');
          if (input) input.value = visible;
          abrirBurbujaTranscripcion(visible + (finalTexto ? "" : " ..."), false);
        }

        if (finalTexto.trim()) {
          _ejecutarVozYa(rec, finalTexto);
          return;
        }

        if (parcial.trim().length > 1) {
          if (_timerSilencioVoz) clearTimeout(_timerSilencioVoz);
          _timerSilencioVoz = setTimeout(() => {
            if (!ordenEjecutadaEnTurno && _ultimoTextoVoz.trim().length > 1) {
              _ejecutarVozYa(rec, _ultimoTextoVoz);
            }
          }, 750);
        }
      };

      rec.onerror = (event) => {
        _limpiarTimersVoz();
        escuchandoAhora = false;
        document.getElementById('btn-mic-wilson')?.classList.remove('escuchando');
        const input = document.getElementById('input-consulta');
        if (input) input.placeholder = "pregunte a wilson...";
        const cod = event?.error || "error";
        let msg = "No pude tomar audio (" + cod + "). Revisá el permiso del micrófono.";
        if (cod === "not-allowed" || cod === "service-not-allowed") {
          msg = "Permiso de micrófono bloqueado. Habilitalo en el navegador.";
        } else if (cod === "no-speech") {
          msg = "No detecté voz. Tocá el micrófono de nuevo y hablá cerca.";
        }
        abrirBurbujaTranscripcion(msg, false);
        hablarWilson(msg);
      };

      rec.onend = () => {
        _limpiarTimersVoz();
        escuchandoAhora = false;
        reproducirBeepWilson("fin");
        document.getElementById('btn-mic-wilson')?.classList.remove('escuchando');
        const input = document.getElementById('input-consulta');
        if (input) input.placeholder = "pregunte a wilson...";

        const textoFinal = (_ultimoTextoVoz || (input ? input.value : "")).trim();
        if (!ordenEjecutadaEnTurno && textoFinal.length > 1) {
          _ejecutarVozYa(rec, textoFinal);
        }
      };

      return rec;
    }

    function toggleMicrofonoWilson() {
      audioDesbloqueado = true;
      try {
        if ('speechSynthesis' in window && window.speechSynthesis.speaking) {
          window.speechSynthesis.cancel();
          setEstadoNeonWilson(false);
        }
      } catch (e) {}

      if (!reconocimientoVoz) reconocimientoVoz = inicializarReconocimientoVoz();
      if (!reconocimientoVoz) {
        hablarWilson("Este navegador no soporta micrófono, socio.");
        return;
      }

      if (escuchandoAhora) {
        const input = document.getElementById('input-consulta');
        const textoActual = (_ultimoTextoVoz || (input ? input.value : "")).trim();
        if (textoActual.length > 1 && !ordenEjecutadaEnTurno) {
          _ejecutarVozYa(reconocimientoVoz, textoActual);
        } else {
          _limpiarTimersVoz();
          try { reconocimientoVoz.stop(); } catch (e) {}
        }
        return;
      }

      try {
        reconocimientoVoz.start();
      } catch (e) {
        try {
          reconocimientoVoz.stop();
          setTimeout(() => { try { reconocimientoVoz.start(); } catch (err) {} }, 120);
        } catch (err) {}
      }
    }

    function coordenadaValidaRegional(lat, lng) {
      return !isNaN(lat) && !isNaN(lng) && lat !== 0 && lng !== 0 && lat <= -22 && lat >= -32 && lng <= -60 && lng >= -70;
    }

    function distanciaMetrosFront(lat1, lon1, lat2, lon2) {
      const R = 6371e3, rad = Math.PI / 180;
      const dLat = (lat2 - lat1) * rad, dLon = (lon2 - lon1) * rad;
      const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                Math.cos(lat1 * rad) * Math.cos(lat2 * rad) *
                Math.sin(dLon / 2) * Math.sin(dLon / 2);
      return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }

    async function cargarTablaFlotaSupabase() {
      const { data, error } = await sb.from('moviles_flota').select('*');
      if (error) {
        console.warn("Aviso leyendo moviles_flota:", error.message);
        return false;
      }
      flotaTabMap = {};
      (data || []).forEach(fila => {
        if (fila.id_canonico) flotaTabMap[canonizarClaveFlota(fila.id_canonico)] = fila;
        if (fila.id_movil_raw) flotaTabMap[canonizarClaveFlota(fila.id_movil_raw)] = fila;
        if (fila.id_movil) flotaTabMap[canonizarClaveFlota(fila.id_movil)] = fila;
        if (fila.nombre) flotaTabMap[canonizarClaveFlota(fila.nombre)] = fila;
      });
      if (adminFlotaDesbloqueado) {
        poblarSelectorFlotaAdmin(document.getElementById("sel-flota-movil")?.value || movilEnfocadoId || "");
      }
      return true;
    }

    function buscarFichaEnFlotaTab(idMovil, nombreMovil) {
      const claves = [
        canonizarClaveFlota(idMovil),
        canonizarClaveFlota(nombreMovil)
      ].filter(Boolean);
      for (const k of claves) {
        if (flotaTabMap[k]) return flotaTabMap[k];
      }
      return {};
    }

    function normalizarFilaVivo(r) {
      return {
        _rowId: r.id,
        id_canonico: r.id_canonico || r.id_movil || "",
        nombre: r.nombre || r.id_canonico || r.id_movil || "",
        lat: r.lat ?? r.latitud,
        lng: r.lng ?? r.longitud,
        velocidad_kmh: r.velocidad_kmh ?? r.velocidad ?? 0,
        estado: r.estado || 'Detenido',
        bateria: r.bateria || '100%',
        cargando: r.cargando,
        combustible: r.combustible,
        km_dia: r.km_dia,
        km_mes: r.km_mes,
        ultimo_registro: r.fecha_hora || r.ultimo_registro || r.creado_en || "",
        link_trasmision: r.link_trasmision,
        ip_camara: r.ip_camara,
        ip: r.ip,
        telefono: r.telefono,
        correo: r.correo,
        direccion: r.direccion,
        notas: r.notas,
        tipo_vehiculo: r.tipo_vehiculo,
        geocerca_asignada: r.geocerca_asignada,
        zona_actual: r.zona_actual
      };
    }

    function consolidarUltimosPorClave(filas) {
      const mapa = new Map();
      (filas || []).forEach(raw => {
        const v = normalizarFilaVivo(raw);
        const idRaw = String(v.id_canonico || "").trim();
        if (!idRaw) return;
        const clave = canonizarClaveFlota(idRaw);
        const prev = mapa.get(clave);
        if (esRegistroMasReciente(v, prev)) {
          mapa.set(clave, v);
        }
      });
      return Array.from(mapa.values()).sort((a, b) => String(a.nombre || "").localeCompare(String(b.nombre || "")));
    }

    async function consultarUltimosVivosPrincipal() {
      const respSheets = await sb
        .from(TABLA_RADAR_SHEETS)
        .select('*')
        .order('id', { ascending: false })
        .limit(500);

      const respVivo = await sb
        .from(TABLA_VIVOS_PRINCIPAL)
        .select('*')
        .order('id', { ascending: false })
        .limit(300);

      const combinadas = [
        ...(Array.isArray(respSheets.data) ? respSheets.data : []),
        ...(Array.isArray(respVivo.data) ? respVivo.data : [])
      ];

      if (combinadas.length > 0) {
        return { data: consolidarUltimosPorClave(combinadas), error: null };
      }

      return {
        data: [],
        error: respSheets.error || respVivo.error || null
      };
    }

    async function refrescarMovilesVivoSupabase() {
      try {
        const [{ data: vivos, error }] = await Promise.all([
          consultarUltimosVivosPrincipal(),
          cargarTablaFlotaSupabase()
        ]);

        if (error) {
          console.error("Error leyendo telemetría en Supabase:", error.message);
          actualizarEstadoConexionNube("ERROR VIVOS", "error");
          return;
        }
        ultimosVivosRaw = vivos || [];
        actualizarEstadoConexionNube("V10.2 LIVE ●", "ok");
        renderizarFlota(ultimosVivosRaw);
      } catch (err) {
        console.error("Fallo de red en refrescarMovilesVivoSupabase:", err);
        actualizarEstadoConexionNube("SIN RED", "error");
      }
    }

    async function refrescarAlertasPendientesSupabase() {
      try {
        const { data: alertas, error } = await sb
          .from('historico_alertas')
          .select('*')
          .eq('estado', 'PENDIENTE');

        if (error) {
          console.error("Error leyendo historico_alertas en Supabase:", error.message);
          actualizarEstadoConexionNube("ERROR ALERTAS", "warn");
          return;
        }
        alertasActuales = alertas || [];
        actualizarBannerAlertas();
      } catch (err) {
        console.error("Fallo de red en refrescarAlertasPendientesSupabase:", err);
      }
    }

    async function cargarDatosInicialesSupabase() {
      actualizarEstadoConexionNube("CARGANDO...", "warn");
      try {
        const [
          { data: vivos, error: errVivos },
          { data: geos, error: errGeos },
          { data: alertas, error: errAlertas }
        ] = await Promise.all([
          consultarUltimosVivosPrincipal(),
          sb.from('geocercas').select('*').order('id', { ascending: true }),
          sb.from('historico_alertas').select('*').eq('estado', 'PENDIENTE'),
          cargarTablaFlotaSupabase()
        ]);

        const errores = [errVivos, errGeos, errAlertas].filter(Boolean);
        if (errores.length > 0) {
          console.error("Errores en carga inicial Supabase:", errores.map(e => e.message));
          actualizarEstadoConexionNube("SYNC PARCIAL", "error");
        } else {
          actualizarEstadoConexionNube("V10.2 LIVE ●", "ok");
        }

        if (geos) geocercasActuales = geos;
        if (alertas) {
          alertasActuales = alertas;
          actualizarBannerAlertas();
        }
        if (vivos) {
          ultimosVivosRaw = vivos;
          renderizarFlota(ultimosVivosRaw);
        } else {
          document.getElementById('lista-moviles').innerHTML =
            '<div style="text-align:center; color:#FCA5A5; padding:15px; font-size:0.78rem;">No se pudieron cargar los móviles desde Supabase.</div>';
        }
      } catch (err) {
        console.error("Error crítico en cargarDatosInicialesSupabase:", err);
        actualizarEstadoConexionNube("ERROR NUBE", "error");
        document.getElementById('lista-moviles').innerHTML =
          '<div style="text-align:center; color:#FCA5A5; padding:15px; font-size:0.78rem;">Error de conexión con Supabase Cloud.</div>';
      }
    }

    function suscribirRealtimeSupabase() {
      try {
        sb.channel('bunker-er9-v10-live')
          .on('postgres_changes', { event: '*', schema: 'public', table: TABLA_VIVOS_PRINCIPAL }, async () => {
            await refrescarMovilesVivoSupabase();
          })
          .on('postgres_changes', { event: '*', schema: 'public', table: TABLA_RADAR_SHEETS }, async () => {
            await refrescarMovilesVivoSupabase();
          })
          .on('postgres_changes', { event: '*', schema: 'public', table: 'moviles_flota' }, async () => {
            await cargarTablaFlotaSupabase();
            if (ultimosVivosRaw.length > 0) renderizarFlota(ultimosVivosRaw);
          })
          .on('postgres_changes', { event: '*', schema: 'public', table: 'historico_alertas' }, async () => {
            await refrescarAlertasPendientesSupabase();
          })
          .on('postgres_changes', { event: '*', schema: 'public', table: 'geocercas' }, async () => {
            const { data: geos, error } = await sb.from('geocercas').select('*').order('id', { ascending: true });
            if (!error && geos) {
              geocercasActuales = geos;
              if (capaGeocercas) mostrarGeocercasEnMapa(geocercasActuales, true);
            }
          })
          .subscribe((status) => {
            if (status === 'SUBSCRIBED') {
              actualizarEstadoConexionNube("V10.2 LIVE ●", "ok");
            } else if (status === 'CHANNEL_ERROR' || status === 'TIMED_OUT' || status === 'CLOSED') {
              actualizarEstadoConexionNube("SIN LIVE", "error");
            } else {
              actualizarEstadoConexionNube("CONECTANDO", "warn");
            }
          });
      } catch (err) {
        console.error("Error suscribiendo Realtime:", err);
        actualizarEstadoConexionNube("SIN LIVE", "error");
      }

      if (!timerRefrescoRespaldo) {
        timerRefrescoRespaldo = setInterval(async () => {
          if (!document.hidden) {
            await refrescarMovilesVivoSupabase();
          }
        }, 6000);
      }
    }

    function actualizarBannerAlertas() {
      const banner = document.getElementById('alerta-banner'), texto = document.getElementById('alerta-texto');
      const hayAlertas = Array.isArray(alertasActuales) && alertasActuales.length > 0;
      setMarcoAlertaDashboard(hayAlertas);
      if (hayAlertas) {
        const a = alertasActuales[alertasActuales.length - 1];
        idAlertaActiva = a.id;
        texto.innerHTML = '<b>' + sanitizar(a.nombre_movil) + '</b>: ' + sanitizar(a.tipo_evento) + '<br><span style="font-size:0.65rem; font-weight:normal;">' + sanitizar(a.detalle) + '</span>';
        banner.style.display = 'flex';
      } else {
        banner.style.display = 'none';
        idAlertaActiva = null;
      }
    }

    async function silenciarAlertaActual() {
      if (!idAlertaActiva) return;
      const { error } = await sb
        .from('historico_alertas')
        .update({ estado: 'LEIDA', leida_en: new Date().toISOString() })
        .eq('id', idAlertaActiva);

      if (error) {
        actualizarEstadoConexionNube("ERROR ALERTA", "error");
        hablarWilson("No pude silenciar la alerta en Supabase, socio.");
        return;
      }

      alertasActuales = alertasActuales.filter(x => x.id !== idAlertaActiva);
      actualizarBannerAlertas();
      hablarWilson("Alerta silenciada en Supabase, socio.");
    }

    function encuadrarTodaLaFlota() {
      const coordsValidas = flotaActual
        .filter(m => coordenadaValidaRegional(m.lat, m.lng))
        .map(m => [m.lat, m.lng]);
      if (coordsValidas.length > 1) {
        map.fitBounds(coordsValidas, { padding: [55, 55], maxZoom: 15, animate: false });
      } else if (coordsValidas.length === 1) {
        map.setView(coordsValidas[0], 15, { animate: false });
      }
    }

    function normalizarTelefonoWhatsApp(telRaw) {
      const digitos = String(telRaw || "").replace(/\D+/g, "");
      if (!digitos) return "";
      if (digitos.startsWith("549") && digitos.length >= 12) return digitos;
      if (digitos.startsWith("54") && digitos.length >= 12) return digitos;
      if (digitos.length === 10) return "549" + digitos;
      return digitos;
    }

    function armarUrlWhatsAppMovil(m) {
      if (!m || !coordenadaValidaRegional(m.lat, m.lng)) return null;
      const estadoTxt = m.estado || "Detenido";
      const velTxt = Number(m.velocidad || 0);
      const mapsUrl = "https://www.google.com/maps?q=" + m.lat + "," + m.lng;
      const mensaje =
        "*Búnker ER9 V10.2 - Ubicación de " + m.nombre + "*\n" +
        "Estado: " + estadoTxt + "\n" +
        "Velocidad: " + velTxt + " km/h\n" +
        "Combustible: " + (m.combustible || "N/D") + " | Batería: " + (m.bateria || "N/D") + "\n" +
        "Mapa: " + mapsUrl;

      const telLimpio = normalizarTelefonoWhatsApp(m.telefono);
      const baseUrl = telLimpio
        ? ("https://api.whatsapp.com/send?phone=" + telLimpio + "&text=")
        : "https://api.whatsapp.com/send?text=";

      return baseUrl + encodeURIComponent(mensaje);
    }

    function renderizarFlota(vivosRaw) {
      const listaContainer = document.getElementById('lista-moviles');
      const moviles = vivosRaw.map(v => {
        const idMov = v.id_canonico || v.id_movil || "";
        const ficha = buscarFichaEnFlotaTab(idMov, v.nombre);
        const linkRaw = String(v.link_trasmision || ficha.link_trasmision || "").trim();
        const esLinkReal = /^https?:\/\//i.test(linkRaw) && !/transmisi[oó]n en vivo/i.test(linkRaw);

        const ipRespaldoRaw = String(v.ip_camara || v.ip || ficha.ip_privada || "").trim();
        const ipRespaldo = (ipRespaldoRaw && !/transmisi[oó]n en vivo/i.test(ipRespaldoRaw)) ? ipRespaldoRaw : "";

        const destinoCamara = esLinkReal ? linkRaw : ipRespaldo;

        return {
          id: idMov,
          nombre: ficha.nombre || v.nombre || idMov,
          lat: parseFloat(String(v.lat).replace(',', '.')),
          lng: parseFloat(String(v.lng).replace(',', '.')),
          velocidad: Number(v.velocidad_kmh || 0),
          estado: v.estado || 'Detenido',
          bateria: v.bateria || '100%',
          cargando: Boolean(v.cargando),
          combustible: v.combustible || '100%',
          km_dia: Number(v.km_dia || 0),
          km_mes: Number(v.km_mes || 0),
          ultimo_registro: v.ultimo_registro ? new Date(v.ultimo_registro).toLocaleString('es-AR') : 'no disponible',
          tipo_vehiculo: ficha.tipo_vehiculo || v.tipo_vehiculo || 'camion',
          telefono: String(ficha.telefono || v.telefono || "").trim(),
          correo: String(ficha.correo_movil || v.correo || "").trim(),
          direccion: String(ficha.direccion || v.direccion || "").trim(),
          notas: String(ficha.notas || v.notas || "").trim(),
          link_trasmision: linkRaw,
          ip: destinoCamara,
          zona_actual: String(ficha.geocerca_asignada || v.geocerca_asignada || v.zona_actual || "").trim()
        };
      });

      flotaActual = moviles;
      let countMov = 0, countDet = 0;
      const fragmento = document.createDocumentFragment();
      const ahoraMs = Date.now();

      moviles.forEach(m => {
        const vel = m.velocidad;
        const estadoActual = (m.estado === "En movimiento") ? "En movimiento" : "Detenido";
        if (estadoActual === "En movimiento") countMov++; else countDet++;

        if (!primeraVez && estadosPreviosMoviles[m.id]) {
          const prev = estadosPreviosMoviles[m.id];
          const claveAviso = m.id + "_" + estadoActual;
          const haceMs = ahoraMs - (ultimoAvisoEstadoTs[claveAviso] || 0);
          if (prev.estado === "Detenido" && estadoActual === "En movimiento" && haceMs > 45000) {
            ultimoAvisoEstadoTs[claveAviso] = ahoraMs;
            hablarWilson("Atención, socio: el " + m.nombre + " inició movimiento.", true);
          } else if (prev.estado === "En movimiento" && estadoActual === "Detenido" && haceMs > 45000) {
            ultimoAvisoEstadoTs[claveAviso] = ahoraMs;
            hablarWilson("Atención, socio: el " + m.nombre + " pasó a detenido.", true);
          }
          if (vel > 60 && prev.velocidad <= 60 && haceMs > 60000) {
            ultimoAvisoEstadoTs[claveAviso] = ahoraMs;
            hablarWilson("Atención: el " + m.nombre + " supera la velocidad habitual con " + vel + " kilómetros por hora, socio.", true);
          }
        }
        estadosPreviosMoviles[m.id] = { estado: estadoActual, velocidad: vel };

        if (movilSeguimientoId === m.id && coordenadaValidaRegional(m.lat, m.lng)) {
          map.panTo([m.lat, m.lng], { animate: false });
        }

        if (coordenadaValidaRegional(m.lat, m.lng)) {
          const claseNeon = (estadoActual === "En movimiento") ? 'neonu-movimiento' : 'neonu-detenido';
          const nomLimpio = sanitizar(m.nombre), idLimpio = sanitizar(m.id);
          const htmlEtiqueta = '<div class="custom-movil-label ' + claseNeon + '" onclick="enfocarMovilPorId(\'' + idLimpio + '\')"><b>' + nomLimpio + '</b><br><span style="font-size: 10px; color: #9CA3AF;">vel: ' + vel + ' km/h | ' + sanitizar(m.combustible) + '</span></div>';
          const customIcon = L.divIcon({ html: htmlEtiqueta, className: 'marcador-custom', iconSize: [135, 45], iconAnchor: [67, 22] });

          if (marcadores[m.id]) {
            marcadores[m.id].setLatLng([m.lat, m.lng]);
            marcadores[m.id].setIcon(customIcon);
          } else {
            const marker = L.marker([m.lat, m.lng], { icon: customIcon }).addTo(map);
            marker.on('click', () => enfocarMovil(m, false));
            marcadores[m.id] = marker;
          }
          if (movilEnfocadoId === m.id || movilSeguimientoId === m.id) marcadores[m.id].setZIndexOffset(1000);
        }

        const nomLimpio = sanitizar(m.nombre), idLimpio = sanitizar(m.id);
        const urlStreet = coordenadaValidaRegional(m.lat, m.lng) ? ("https://www.google.com/maps/@?api=1&map_action=pano&viewpoint=" + m.lat + "," + m.lng) : "#";
        const urlWsp = armarUrlWhatsAppMovil(m) || "#";
        const badgeCarga = m.cargando
          ? '<i class="fa-solid fa-plug" title="Cargando" style="color:#10B981;"></i>'
          : '<i class="fa-solid fa-battery-half" title="Sin carga"></i>';

        const card = document.createElement('div');
        card.className = 'card-movil' + (movilEnfocadoId === m.id ? ' selected' : '') + (movilSeguimientoId === m.id ? ' siguiendo' : '');
        card.id = 'card-' + idLimpio;
        card.onclick = () => enfocarMovil(m);
        card.innerHTML = '<div class="card-top"><div><div class="movil-nombre">' + nomLimpio + '</div><div class="movil-id">id: ' + idLimpio + (m.zona_actual ? ' · ' + sanitizar(m.zona_actual) : '') + '</div></div><span class="movil-badge ' + (estadoActual === "En movimiento" ? 'badge-movimiento' : 'badge-detenido') + '">' + estadoActual.toLowerCase() + '</span></div>' +
          '<div class="card-body"><div class="card-telemetria-extra"><span class="telemetria-pill">' + badgeCarga + ' ' + sanitizar(m.bateria) + '</span><span class="telemetria-pill" style="color: #FBBF24;"><i class="fa-solid fa-gas-pump"></i> ' + sanitizar(m.combustible) + '</span><span class="telemetria-pill" style="color: #38BDF8;"><i class="fa-solid fa-road"></i> ' + m.km_mes.toFixed(1) + ' km</span></div><div class="card-vel"><i class="fa-solid fa-gauge-high"></i> ' + vel + ' <span style="font-size: 0.65rem;">km/h</span></div></div>' +
          '<div class="card-ficha-extra"><span><i class="fa-solid fa-car-side"></i> ' + sanitizar(m.tipo_vehiculo) + '</span>' + (m.telefono ? '<span><i class="fa-solid fa-phone"></i> ' + sanitizar(m.telefono) + '</span>' : '<span><i class="fa-solid fa-phone"></i> sin tel</span>') + (m.ip ? '<span><i class="fa-solid fa-video"></i> ' + sanitizar(m.ip) + '</span>' : '') + '</div>' +
          (m.correo || m.direccion ? '<div class="card-ficha-extra">' + (m.correo ? '<span><i class="fa-solid fa-envelope"></i> ' + sanitizar(m.correo) + '</span>' : '') + (m.direccion ? '<span><i class="fa-solid fa-location-dot"></i> ' + sanitizar(m.direccion) + '</span>' : '') + '</div>' : '') +
          '<div class="card-acciones" onclick="event.stopPropagation()"><a href="' + urlStreet + '" target="_blank" class="btn-accion btn-street"><i class="fa-solid fa-street-view"></i></a><a href="' + urlWsp + '" target="_blank" class="btn-accion btn-wsp"><i class="fa-brands fa-whatsapp"></i></a><button class="btn-accion btn-ruta" onclick="cargarRutaMovil(\'' + idLimpio + '\', \'' + nomLimpio + '\')"><i class="fa-solid fa-route"></i></button><button class="btn-accion btn-drone" onclick="comandarDrone(\'' + nomLimpio + '\')"><i class="fa-solid fa-helicopter"></i></button><button class="btn-accion btn-cam" onclick="abrirCamaraMovil(\'' + nomLimpio + '\', \'' + sanitizar(m.ip) + '\')"><i class="fa-solid fa-video"></i></button></div>';
        fragmento.appendChild(card);
      });

      listaContainer.innerHTML = '';
      listaContainer.appendChild(fragmento);
      document.getElementById('total-activos').innerText = moviles.length;
      document.getElementById('total-movimiento').innerText = countMov;
      document.getElementById('total-detenidos').innerText = countDet;

      if (adminFlotaDesbloqueado) {
        poblarSelectorFlotaAdmin(document.getElementById("sel-flota-movil")?.value || movilEnfocadoId || "");
      }

      if (primeraVez) {
        primeraVez = false;
        map.invalidateSize();
        encuadrarTodaLaFlota();
        hablarWilson("Búnker ER9 V10.2 conectado para " + USUARIO_DEMO + ". Tenemos " + moviles.length + " móviles en línea, socio.");
      }
    }

    function enfocarMovil(m, textoPersonalizado) {
      if (!m) return;
      movilEnfocadoId = m.id;
      if (adminFlotaDesbloqueado) {
        poblarSelectorFlotaAdmin(m.id);
      }
      if (textoPersonalizado !== false) {
        hablarWilson(textoPersonalizado || ("Enfocando el " + m.nombre + ", socio."));
      }
      document.querySelectorAll('.card-movil').forEach(c => c.classList.remove('selected'));
      const card = document.getElementById('card-' + m.id);
      if (card) {
        card.classList.add('selected');
        if (movilSeguimientoId === m.id) card.classList.add('siguiendo');
        card.scrollIntoView({ behavior: 'auto', block: 'nearest' });
      }
      Object.values(marcadores).forEach(mk => mk.setZIndexOffset(0));
      if (marcadores[m.id]) marcadores[m.id].setZIndexOffset(1000);
      if (coordenadaValidaRegional(m.lat, m.lng)) {
        map.setView([m.lat, m.lng], 17, { animate: false });
      }
    }

    function enfocarMovilPorId(id) { const m = flotaActual.find(x => x.id === id); if (m) enfocarMovil(m); }
    function comandarDrone(nombreMovil) {
      abrirConsolaDron("SEGUIMIENTO AÉREO", "OBJETIVO: " + nombreMovil);
      hablarWilson("Desplegando patrullaje de dron sobre el " + nombreMovil + ", socio.");
    }
    function ejecutarComandoGlobalDrone(accion) {
      const low = normalizarTextoComando(accion);
      if (low.includes("aterrizar") || low.includes("retorno") || low.includes("rtb")) {
        cerrarConsolaDron();
        hablarWilson("Dron retornando a base, socio.");
      } else if (low.includes("perimetro")) {
        abrirConsolaDron("RUTA PERIMETRAL", "PERÍMETRO BASE ER9");
        hablarWilson("Dron iniciando ruta perimetral, socio.");
      } else if (low.includes("seguimiento")) {
        abrirConsolaDron("MODO SEGUIMIENTO", movilSeguimientoId ? ("MÓVIL " + movilSeguimientoId) : "FLOTA ACTIVA");
        hablarWilson("Dron en modo seguimiento, socio.");
      } else {
        abrirConsolaDron("DESPEGUE Y ÓRBITA", "PATRULLAJE AÉREO");
        hablarWilson("Comando de dron en ejecución: " + accion + ", socio.");
      }
    }

    function obtenerVariantesIdMovil(idMovil) {
      const base = String(idMovil || "").trim();
      const lower = base.toLowerCase().replace(/\s+/g, "");
      const numMatch = lower.match(/\d+/);
      const setIds = new Set([base, lower]);
      if (numMatch) {
        const n = numMatch[0];
        setIds.add(n);
        setIds.add("movil" + n);
        setIds.add("movil " + n);
        setIds.add("Movil " + n);
        setIds.add("Móvil " + n);
      }
      return Array.from(setIds).filter(Boolean);
    }

    function ordenarPuntosCronologicamente(puntosRaw) {
      return (puntosRaw || [])
        .map((p, idxOriginal) => ({
          lat: parseFloat(String(p.latitud ?? p.lat ?? "").replace(',', '.')),
          lng: parseFloat(String(p.longitud ?? p.lng ?? "").replace(',', '.')),
          ts: parsearTimestampSeguro(p.fecha_hora || p.creado_en || p.ultimo_registro || ""),
          rowId: Number(p.id ?? idxOriginal),
          idxOriginal
        }))
        .filter(pt => coordenadaValidaRegional(pt.lat, pt.lng))
        .sort((a, b) => {
          if (a.ts > 0 && b.ts > 0 && a.ts !== b.ts) return a.ts - b.ts;
          if (!Number.isNaN(a.rowId) && !Number.isNaN(b.rowId) && a.rowId !== b.rowId) return a.rowId - b.rowId;
          return a.idxOriginal - b.idxOriginal;
        });
    }

    function podarPuntosRuta(puntosRaw) {
      const validos = ordenarPuntosCronologicamente(puntosRaw);
      if (validos.length <= 20) return validos.map(v => [v.lat, v.lng]);

      const podados = [validos[0]];
      for (let i = 1; i < validos.length - 1; i++) {
        const prev = podados[podados.length - 1];
        const curr = validos[i];
        const distM = distanciaMetrosFront(prev.lat, prev.lng, curr.lat, curr.lng);
        const dtMin = (prev.ts && curr.ts) ? ((curr.ts - prev.ts) / 60000) : 0;
        if (distM >= 4 || dtMin >= 1) podados.push(curr);
      }
      podados.push(validos[validos.length - 1]);
      return podados.map(v => [v.lat, v.lng]);
    }

    async function cargarRutaMovil(idMovil, nombreMovil) {
      movilRutaActiva = { id: idMovil, nombre: nombreMovil };
      const fechaSel = document.getElementById('input-fecha-filtro').value;
      hablarWilson("Consultando recorrido del " + nombreMovil + ", socio...");

      const variantesId = obtenerVariantesIdMovil(idMovil);
      const desde = fechaSel + "T00:00:00-03:00";
      const hasta = fechaSel + "T23:59:59-03:00";

      let { data: puntos, error } = await sb
        .from(TABLA_RADAR_SHEETS)
        .select('*')
        .in('id_movil', variantesId)
        .gte('fecha_hora', desde)
        .lte('fecha_hora', hasta)
        .order('id', { ascending: true })
        .limit(1500);

      let etiquetaFecha = fechaSel;

      if (!error && (!puntos || puntos.length === 0)) {
        const respUltSheets = await sb
          .from(TABLA_RADAR_SHEETS)
          .select('*')
          .in('id_movil', variantesId)
          .order('id', { ascending: false })
          .limit(200);

        if (!respUltSheets.error && respUltSheets.data && respUltSheets.data.length > 0) {
          puntos = respUltSheets.data;
          etiquetaFecha = "últimos registros";
        } else {
          const respUltHist = await sb
            .from('radar_historial')
            .select('*')
            .in('id_canonico', variantesId)
            .order('id', { ascending: false })
            .limit(200);
          if (!respUltHist.error && respUltHist.data && respUltHist.data.length > 0) {
            puntos = respUltHist.data;
            etiquetaFecha = "historial previo";
          } else if (respUltHist.error) {
            error = respUltHist.error;
          }
        }
      }

      if (error) {
        actualizarEstadoConexionNube("ERROR RUTA", "warn");
      }

      limpiarRutaMapa();
      movilRutaActiva = { id: idMovil, nombre: nombreMovil };

      const coords = (puntos && puntos.length > 0) ? podarPuntosRuta(puntos) : [];

      if (coords.length === 0) {
        document.getElementById('ruta-titulo-movil').innerText = 'recorrido: ' + sanitizar(nombreMovil);
        document.getElementById('ruta-leyenda-dias').innerHTML = '<div class="item-leyenda-dia"><div class="color-dot-leyenda" style="background:#EF4444"></div><span>Sin puntos registrados (' + sanitizar(etiquetaFecha) + ')</span></div>';
        document.getElementById('ruta-info-panel').style.display = 'flex';
        hablarWilson("No encontré puntos válidos de recorrido para el " + nombreMovil + ", socio.");
        return;
      }

      capaRutaActual = L.featureGroup();
      if (coords.length > 1) {
        capaRutaActual.addLayer(L.polyline(coords, { color: '#1E3A8A', weight: 9, opacity: 0.45 }));
        capaRutaActual.addLayer(L.polyline(coords, { color: '#1D4ED8', weight: 4, opacity: 0.92 }));
      }
      coords.forEach((c, idx) => {
        const esIni = idx === 0, esFin = idx === coords.length - 1;
        L.circleMarker(c, {
          radius: (esIni || esFin) ? 7 : 3.5,
          fillColor: esIni ? '#10B981' : (esFin ? '#EF4444' : '#1E3A8A'),
          color: '#FFFFFF', weight: 1.5, fillOpacity: 0.88
        }).addTo(capaRutaActual);
      });

      capaRutaActual.addTo(map);
      if (coords.length > 1) {
        map.fitBounds(capaRutaActual.getBounds(), { padding: [50, 50], maxZoom: 17, animate: false });
      } else {
        map.setView(coords[0], 17, { animate: false });
      }
      document.getElementById('ruta-titulo-movil').innerText = 'recorrido: ' + sanitizar(nombreMovil);
      document.getElementById('ruta-leyenda-dias').innerHTML = '<div class="item-leyenda-dia"><div class="color-dot-leyenda" style="background:#1D4ED8"></div><span>' + sanitizar(etiquetaFecha) + ' (' + coords.length + ' pts)</span></div>';
      document.getElementById('ruta-info-panel').style.display = 'flex';

      hablarWilson("Recorrido del " + nombreMovil + " trazado con " + coords.length + " puntos, socio.");
    }

    function limpiarRutaMapa() {
      if (capaRutaActual) { map.removeLayer(capaRutaActual); capaRutaActual = null; }
      if (!capaGeocercas) document.getElementById('ruta-info-panel').style.display = 'none';
      movilRutaActiva = null;
    }

    function limpiarGeocercasDelMapa(conVoz = true) {
      if (capaGeocercas) { map.removeLayer(capaGeocercas); capaGeocercas = null; }
      if (!capaRutaActual) document.getElementById('ruta-info-panel').style.display = 'none';
      if (conVoz) hablarWilson("Geocercas retiradas del mapa, socio.");
    }

    function mostrarGeocercasEnMapa(zonas, silencioso = false) {
      if (capaGeocercas) { map.removeLayer(capaGeocercas); capaGeocercas = null; }
      if (!zonas || zonas.length === 0) {
        if (!silencioso) hablarWilson("No hay geocercas cargadas en Supabase, socio.");
        return;
      }
      capaGeocercas = L.featureGroup();
      const panelLeyenda = document.getElementById('ruta-leyenda-dias');
      panelLeyenda.innerHTML = '';
      zonas.forEach((z, idx) => {
        const numLabel = idx + 1;
        const radioNum = Number(z.radio_metros || z.radio || 0);
        const circulo = L.circle([z.lat, z.lng], { radius: radioNum, color: '#06B6D4', fillColor: '#06B6D4', fillOpacity: 0.18, weight: 2.5 });
        circulo.bindTooltip('#' + numLabel + ' ' + sanitizar(z.nombre) + ' (' + radioNum + 'm)', { permanent: true, direction: 'center', className: 'custom-movil-label' });
        capaGeocercas.addLayer(circulo);
        panelLeyenda.innerHTML += '<div class="item-leyenda-dia"><div class="color-dot-leyenda" style="background: #06B6D4"></div><span>#' + numLabel + ' ' + sanitizar(z.nombre) + ' (' + radioNum + ' m)</span></div>';
      });
      capaGeocercas.addTo(map);
      map.fitBounds(capaGeocercas.getBounds(), { padding: [50, 50], animate: false });
      document.getElementById('ruta-titulo-movil').innerText = 'geocercas activas (' + zonas.length + ')';
      document.getElementById('ruta-info-panel').style.display = 'flex';
      if (!silencioso) hablarWilson("Mostrando " + zonas.length + " geocercas autorizadas desde Supabase, socio.");
    }

    function normalizarTextoComando(frase) {
      let limpio = String(frase || "")
        .toLowerCase()
        .normalize("NFD").replace(/[\u0300-\u036f]/g, "")
        .replace(/(\d)[.\s]+(?=\d{3}\b)/g, "$1")
        .replace(/\bgeo\s*cerca\b|\bgeo\s*serca\b|\bgeoserka\b/g, "geocerca")
        .replace(/[^\w\s]/gi, ' ')
        .replace(/\s+/g, ' ')
        .trim();

      const numMap = {
        "cero": "0", "uno": "1", "una": "1", "dos": "2", "tres": "3",
        "cuatro": "4", "cinco": "5", "seis": "6", "siete": "7", "ocho": "8",
        "nueve": "9", "diez": "10", "once": "11", "doce": "12",
        "veinte": "20", "treinta": "30", "cuarenta": "40", "cincuenta": "50",
        "cien": "100", "ciento": "100", "doscientos": "200", "trescientos": "300",
        "cuatrocientos": "400", "quinientos": "500", "mil": "1000"
      };

      for (const [palabra, digito] of Object.entries(numMap)) {
        limpio = limpio.replace(new RegExp(`\\b${palabra}\\b`, "g"), digito);
      }
      return limpio.trim();
    }

    function extraerParametrosEdicionGeocerca(tLow) {
      const matchGeo =
        tLow.match(/\b(?:geocerca|zona|predio)\s*(?:numero|nro|n)?\s*(\d+)\b/) ||
        tLow.match(/\beditar\s+(?:la\s+|el\s+)?(\d+)\b/);

      const idxGeo = matchGeo ? parseInt(matchGeo[1], 10) - 1 : -1;
      const resto = matchGeo ? tLow.replace(matchGeo[0], " ") : tLow;

      const matchRadio =
        resto.match(/\b(\d+)\s*(?:m|mts|metros)\b/) ||
        resto.match(/\ba\s+(\d+)\b/) ||
        resto.match(/\ben\s+(\d+)\b/);

      const radio = matchRadio ? parseInt(matchRadio[1], 10) : NaN;
      return { idxGeo, radio };
    }

    function buscarMovilEnFlota(frase) {
      const limpio = normalizarTextoComando(frase);

      const matchExplicito = limpio.match(/\b(?:movil|unidad|camion|vehiculo|flete)\s*(\d+)\b/);
      if (matchExplicito) {
        const numBuscado = matchExplicito[1];
        const porNombre = flotaActual.find(m =>
          normalizarTextoComando(m.nombre).match(new RegExp(`\\b(?:movil|unidad|camion|vehiculo)?\\s*${numBuscado}\\b`))
        );
        if (porNombre) return porNombre;

        const porId = flotaActual.find(m =>
          normalizarTextoComando(m.id) === `movil${numBuscado}` ||
          normalizarTextoComando(m.id) === numBuscado
        );
        if (porId) return porId;
      }

      if (limpio.includes("azul")) {
        return flotaActual.find(m => m.id === "24848479" || normalizarTextoComando(m.nombre).includes("azul")) || null;
      }
      if (limpio.includes("blanco")) {
        return flotaActual.find(m => m.id === "47961388" || normalizarTextoComando(m.nombre).includes("blanco")) || null;
      }
      if (limpio.includes("auditor") || limpio.includes("jose") || limpio.includes("paez")) {
        return flotaActual.find(m => m.id === "31222059" || normalizarTextoComando(m.nombre).includes("auditor")) || null;
      }
      if (limpio.includes("admin") || limpio.includes("syta")) {
        return flotaActual.find(m => m.id === "77903373" || normalizarTextoComando(m.nombre).includes("syta")) || null;
      }

      const porNombreDirecto = flotaActual.find(m => limpio.includes(normalizarTextoComando(m.nombre)));
      if (porNombreDirecto) return porNombreDirecto;

      const matchNumeroSuelto = limpio.match(/\b(\d+)\b/);
      if (matchNumeroSuelto) {
        const num = matchNumeroSuelto[1];
        return flotaActual.find(m =>
          normalizarTextoComando(m.nombre).endsWith(` ${num}`) ||
          normalizarTextoComando(m.id) === `movil${num}`
        ) || null;
      }

      return null;
    }

    function forzarReporteWilson() {
      const enMarcha = flotaActual.filter(m => m.estado === "En movimiento");
      const txtMarcha = enMarcha.length > 0 ? (enMarcha.length + " unidades en marcha: " + enMarcha.map(m => m.nombre).join(", ") + ".") : "Toda la flota se encuentra detenida.";
      hablarWilson("Reporte Búnker ER9 V10.2. " + txtMarcha + " Hay " + alertasActuales.length + " alertas pendientes.");
    }

    async function enviarConsultaTexto() {
      const input = document.getElementById('input-consulta');
      const texto = input ? input.value.trim() : "";
      if (!texto) return;
      input.value = '';
      abrirBurbujaTranscripcion(texto, false);

      const tLow = normalizarTextoComando(texto);

      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.cerrarBurbuja)) {
        cerrarBurbujaWilson();
        hablarWilson("Burbuja cerrada, socio.");
        return;
      }
      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.listarComandos)) {
        mostrarListaComandosWilson(true);
        return;
      }
      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.dejarSeguir)) {
        detenerSeguimientoMovil(true);
        return;
      }

      const esOrdenGeocerca = /\b(geocerca|geocercas|geo\s*cerca|geoserka|zona|zonas|predio|predios)\b/.test(tLow);
      if (esOrdenGeocerca) {
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.limpiarGeocerca)) {
          limpiarGeocercasDelMapa(true);
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.editarGeocerca)) {
          const { idxGeo, radio: nuevoRadio } = extraerParametrosEdicionGeocerca(tLow);

          if (idxGeo >= 0 && geocercasActuales[idxGeo] && !isNaN(nuevoRadio) && nuevoRadio > 0) {
            const z = geocercasActuales[idxGeo];
            const radioAnterior = Number(z.radio_metros || z.radio || 0);
            z.radio_metros = nuevoRadio;
            z.radio = nuevoRadio;
            mostrarGeocercasEnMapa(geocercasActuales, true);

            const { error: errUpdateGeo } = await sb
              .from("geocercas")
              .update({ radio_metros: nuevoRadio })
              .eq("id", z.id);

            if (errUpdateGeo) {
              z.radio_metros = radioAnterior;
              z.radio = radioAnterior;
              mostrarGeocercasEnMapa(geocercasActuales, true);
              actualizarEstadoConexionNube("ERROR GEO", "error");
              hablarWilson("No pude guardar el cambio de " + z.nombre + " en Supabase, socio.");
            } else {
              hablarWilson("Listo, " + z.nombre + " actualizada a " + nuevoRadio + " metros en la nube, socio.");
            }
            return;
          }
          hablarWilson("Decime el número de geocerca y los metros, por ejemplo: editar geocerca 1 a 500 metros, socio.");
          return;
        }
        mostrarGeocercasEnMapa(geocercasActuales, false);
        return;
      }

      const esOrdenDron = /\b(dron|drone|despegar|aterrizar|orbitar|perimetro|perimetral|rtb|retorno|vigilar)\b/.test(tLow);
      if (esOrdenDron) {
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.aterrizarDron)) {
          cerrarConsolaDron();
          hablarWilson("Dron retornando a base, socio.");
          return;
        }
        const movDron = /\b(movil|móvil|unidad|camion|camión)\b/.test(tLow) ? buscarMovilEnFlota(texto) : null;
        if (movDron) comandarDrone(movDron.nombre);
        else ejecutarComandoGlobalDrone(tLow);
        return;
      }

      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.cerrarCamara)) {
        cerrarCamaraMovil();
        return;
      }
      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.limpiarMapa)) {
        limpiarRutaMapa();
        limpiarGeocercasDelMapa(false);
        detenerSeguimientoMovil(false);
        encuadrarTodaLaFlota();
        hablarWilson("Mapa despejado y flota completa en pantalla, socio.");
        return;
      }
      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.resumenFlota)) {
        forzarReporteWilson();
        return;
      }
      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.verTodos)) {
        movilEnfocadoId = null;
        detenerSeguimientoMovil(false);
        document.querySelectorAll('.card-movil').forEach(c => c.classList.remove('selected'));
        encuadrarTodaLaFlota();
        hablarWilson("Mostrando toda la flota, socio.");
        return;
      }

      const movilDirecto = buscarMovilEnFlota(texto);

      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.seguirMovil)) {
        if (movilDirecto) activarSeguimientoMovil(movilDirecto);
        else hablarWilson("Decime qué móvil querés seguir en el mapa, socio.");
        return;
      }

      if (tieneAlgunComando(tLow, COMANDOS_ALIAS.kilometros)) {
        if (movilDirecto) {
          enfocarMovil(movilDirecto, "El " + movilDirecto.nombre + " lleva " + movilDirecto.km_dia.toFixed(2) + " kilómetros hoy y " + movilDirecto.km_mes.toFixed(2) + " kilómetros en el mes, socio.");
        } else {
          const sDia = flotaActual.reduce((acc, m) => acc + m.km_dia, 0);
          const sMes = flotaActual.reduce((acc, m) => acc + m.km_mes, 0);
          hablarWilson("Toda la flota suma " + sDia.toFixed(1) + " kilómetros hoy y " + sMes.toFixed(1) + " kilómetros en el mes, socio.");
        }
        return;
      }

      if (movilDirecto) {
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.telefono)) {
          const telTxt = movilDirecto.telefono ? ("su teléfono es " + movilDirecto.telefono) : "no tiene teléfono registrado";
          enfocarMovil(movilDirecto, "El " + movilDirecto.nombre + " " + telTxt + ", socio.");
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.horaRegistro)) {
          enfocarMovil(movilDirecto, "El último registro del " + movilDirecto.nombre + " fue " + movilDirecto.ultimo_registro + ", socio.");
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.rutaMovil)) {
          if (tLow.includes("ayer")) {
            const d = new Date();
            d.setDate(d.getDate() - 1);
            document.getElementById('input-fecha-filtro').value = d.toLocaleDateString('en-CA');
          }
          cargarRutaMovil(movilDirecto.id, movilDirecto.nombre);
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.camaraMovil)) {
          enfocarMovil(movilDirecto, false);
          abrirCamaraMovil(movilDirecto.nombre, movilDirecto.ip);
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.combustible)) {
          enfocarMovil(movilDirecto, "Combustible del " + movilDirecto.nombre + " al " + movilDirecto.combustible + ", socio.");
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.bateria)) {
          const estadoCargaTxt = movilDirecto.cargando ? "y está cargando" : "y está desenchufado";
          enfocarMovil(movilDirecto, "Batería del " + movilDirecto.nombre + " al " + movilDirecto.bateria + " " + estadoCargaTxt + ", socio.");
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.fichaCompleta)) {
          const velTxt = movilDirecto.velocidad > 0
            ? ("en movimiento a " + movilDirecto.velocidad + " kilómetros por hora")
            : "detenido";
          const telFicha = movilDirecto.telefono ? (", teléfono " + movilDirecto.telefono) : ", sin teléfono cargado";
          const mailFicha = movilDirecto.correo ? (", correo " + movilDirecto.correo) : "";
          const dirFicha = movilDirecto.direccion ? (", dirección " + movilDirecto.direccion) : "";
          enfocarMovil(
            movilDirecto,
            "Ficha del " + movilDirecto.nombre + ": " + velTxt +
            ", combustible al " + movilDirecto.combustible +
            ", batería al " + movilDirecto.bateria +
            telFicha + mailFicha + dirFicha +
            ", último registro " + movilDirecto.ultimo_registro + ", socio."
          );
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.whatsapp)) {
          const urlWsp = armarUrlWhatsAppMovil(movilDirecto);
          if (urlWsp) {
            window.open(urlWsp, "_blank", "noopener,noreferrer");
            hablarWilson("Abriendo WhatsApp con la ubicación del " + movilDirecto.nombre + ", socio.");
          } else {
            hablarWilson("El " + movilDirecto.nombre + " no tiene coordenadas válidas para enviar por WhatsApp, socio.");
          }
          return;
        }
        if (tieneAlgunComando(tLow, COMANDOS_ALIAS.calle)) {
          if (coordenadaValidaRegional(movilDirecto.lat, movilDirecto.lng)) {
            const urlStreet = "https://www.google.com/maps/@?api=1&map_action=pano&viewpoint=" + movilDirecto.lat + "," + movilDirecto.lng;
            window.open(urlStreet, "_blank", "noopener,noreferrer");
            hablarWilson("Abriendo vista de calle del " + movilDirecto.nombre + ", socio.");
          } else {
            hablarWilson("El " + movilDirecto.nombre + " no tiene coordenadas válidas para vista de calle, socio.");
          }
          return;
        }
        enfocarMovil(
          movilDirecto,
          "El " + movilDirecto.nombre + " está " + movilDirecto.estado +
          " a " + movilDirecto.velocidad + " kilómetros por hora, socio."
        );
        return;
      }

      hablarWilson("No encontré ese móvil o comando, socio.");
    }

    cargarDatosInicialesSupabase();
    suscribirRealtimeSupabase();
  </script>
</body>
</html>
