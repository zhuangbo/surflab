# UI Components Reference

Complete CSS styles for math surface visualization interfaces.

## Toggle Group (Icon Switches)

```css
/* Container */
.toggle-group {
    display: flex;
    justify-content: center;
    gap: 12px;
    padding: 10px;
    background: rgba(255, 255, 255, 0.03);
    border-radius: 12px;
}

/* Individual toggle button */
.toggle-item {
    position: relative;
    width: 44px;
    height: 44px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1em;
    cursor: pointer;
    transition: all 0.3s ease;
    background: rgba(255, 255, 255, 0.08);
    color: rgba(255, 255, 255, 0.35);
}

.toggle-item:hover {
    transform: translateY(-3px) scale(1.05);
}

.toggle-item.active {
    background: linear-gradient(135deg, #00d4ff, #ff6b6b);
    color: #000;
    box-shadow: 0 4px 20px rgba(0, 212, 255, 0.4);
}

/* Tooltip */
.toggle-tooltip {
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    margin-bottom: 8px;
    padding: 5px 10px;
    background: rgba(0, 0, 0, 0.9);
    color: rgba(255, 255, 255, 0.9);
    font-size: 0.7em;
    white-space: nowrap;
    border-radius: 6px;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
    pointer-events: none;
    border: 1px solid rgba(255, 255, 255, 0.1);
    z-index: 100;
}

.toggle-tooltip::after {
    content: '';
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid transparent;
    border-top-color: rgba(0, 0, 0, 0.9);
}

.toggle-item:hover .toggle-tooltip {
    opacity: 1;
    visibility: visible;
}
```

## Segmented Control (Mode Selector)

```css
/* Container - dark pill background */
.mode-selector {
    display: flex;
    padding: 4px;
    background: rgba(0, 0, 0, 0.4);
    border-radius: 12px;
    border: 1px solid rgba(255, 255, 255, 0.1);
}

/* Individual mode button */
.mode-item {
    position: relative;
    flex: 1;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1em;
    cursor: pointer;
    transition: all 0.25s ease;
    background: transparent;
    color: rgba(255, 255, 255, 0.5);
    border-radius: 8px;
}

/* Rounded corners for first/last items */
.mode-item:first-child {
    border-radius: 8px 2px 2px 8px;
}

.mode-item:last-child {
    border-radius: 2px 8px 8px 2px;
}

.mode-item:hover {
    color: rgba(255, 255, 255, 0.8);
}

/* Active state with gradient */
.mode-item.active {
    background: linear-gradient(135deg, #00d4ff, #ff6b6b);
    color: #000;
    box-shadow: 0 2px 8px rgba(0, 212, 255, 0.3);
}

/* Tooltip (same structure as toggle-tooltip) */
.mode-tooltip {
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    margin-bottom: 8px;
    padding: 5px 10px;
    background: rgba(0, 0, 0, 0.9);
    color: rgba(255, 255, 255, 0.9);
    font-size: 0.7em;
    white-space: nowrap;
    border-radius: 6px;
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
    pointer-events: none;
    border: 1px solid rgba(255, 255, 255, 0.1);
    z-index: 100;
}

.mode-tooltip::after {
    content: '';
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid transparent;
    border-top-color: rgba(0, 0, 0, 0.9);
}

.mode-item:hover .mode-tooltip {
    opacity: 1;
    visibility: visible;
}
```

## Color Theme Selector

```css
.color-presets {
    display: flex;
    justify-content: center;
    gap: 8px;
}

.color-dot {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    cursor: pointer;
    border: 2px solid transparent;
    transition: all 0.2s;
}

.color-dot:hover {
    transform: scale(1.1);
}

.color-dot.active {
    border-color: #fff;
    box-shadow: 0 0 10px currentColor;
}
```

## Parameter Sliders

```css
.slider {
    width: 100%;
    height: 6px;
    border-radius: 3px;
    background: rgba(255, 255, 255, 0.1);
    outline: none;
    -webkit-appearance: none;
}

.slider::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: linear-gradient(135deg, #00d4ff, #ff6b6b);
    cursor: pointer;
    box-shadow: 0 2px 10px rgba(0, 212, 255, 0.4);
    transition: transform 0.2s;
}

.slider::-webkit-slider-thumb:hover {
    transform: scale(1.2);
}
```

## Panel Header

```css
.panel-header {
    display: grid;
    grid-template-columns: 36px 1fr 36px;
    align-items: center;
    margin-bottom: 16px;
    padding-bottom: 12px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.panel-icon {
    width: 32px;
    height: 32px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #00d4ff;
    font-size: 1em;
}

.panel-title {
    color: #00d4ff;
    font-size: 0.95em;
    font-weight: 600;
    text-align: center;
}

.panel-close {
    background: none;
    border: none;
    color: rgba(255, 255, 255, 0.5);
    font-size: 1.3em;
    cursor: pointer;
    width: 32px;
    height: 32px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: color 0.3s;
}

.panel-close:hover {
    color: #ff6b6b;
}
```

## Floating Control Buttons

```css
.controls {
    position: fixed;
    bottom: 20px;
    left: 20px;
    display: flex;
    gap: 10px;
    z-index: 100;
}

.btn {
    width: 44px;
    height: 44px;
    border-radius: 50%;
    border: none;
    background: linear-gradient(135deg, #00d4ff, #ff6b6b);
    color: #000;
    font-size: 1.1em;
    cursor: pointer;
    box-shadow: 0 4px 15px rgba(0, 212, 255, 0.3);
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
}

.btn:hover {
    transform: translateY(-3px) scale(1.1);
    box-shadow: 0 6px 20px rgba(0, 212, 255, 0.4);
}
```

## Slide-out Panel

```css
.panel {
    position: fixed;
    bottom: 80px;
    right: 20px;
    width: 320px;
    max-height: calc(100vh - 100px);
    overflow-y: auto;
    background: rgba(20, 20, 30, 0.85);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 16px;
    padding: 20px;
    color: #fff;
    z-index: 99;
    transform: translateX(150%);
    transition: transform 0.3s ease;
}

.panel.active {
    transform: translateX(0);
}
```

## Modal Dialog (for slideshows)

```css
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.7);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 1000;
}

.modal-overlay.active {
    display: flex;
}

.modal-content {
    background: rgba(20, 20, 30, 0.95);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 16px;
    padding: 24px;
    width: 90%;
    max-width: 400px;
    max-height: 80vh;
    overflow-y: auto;
    color: #fff;
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
    padding-bottom: 12px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.modal-title {
    color: #00d4ff;
    font-size: 1.1em;
    font-weight: 600;
}

.modal-close {
    background: none;
    border: none;
    color: rgba(255, 255, 255, 0.5);
    font-size: 1.5em;
    cursor: pointer;
    transition: color 0.3s;
}

.modal-close:hover {
    color: #ff6b6b;
}
```

## Parameter Group

```css
.param-group {
    margin-bottom: 16px;
}

.param-label {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
    font-size: 0.85em;
    color: rgba(255, 255, 255, 0.8);
}

.param-value {
    color: #00d4ff;
    font-family: monospace;
    font-weight: 600;
}
```
