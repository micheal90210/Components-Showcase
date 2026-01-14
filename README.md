# Component Logic Showcase

This project demonstrates a set of reusable, pure HTML/CSS components.

## Setup

No build step required. Simply open `index.html` in your browser.

## Components

### Buttons
Class: `.btn`
Variants: `.btn--primary`, `.btn--secondary`, `.btn--outline`, `.btn--ghost`, `.btn--destructive`, `.btn--success`
Sizes: `.btn--sm`, `.btn--lg`

### Inputs
Class: `.input`
Variants: 
- Error: `.input--error`
- With Icon: `.input-wrapper` containing `.input-icon` and `.input--with-icon`
- File: `.file-input`

### Cards
Class: `.card`
Variants: `.card--elevated`, `.card--interactive`

### Badges
Class: `.badge`
Variants: `.badge--primary`, `.badge--secondary`, `.badge--success`, `.badge--warning`, `.badge--error`, `.badge--info`

### Alerts
Class: `.alert`
Variants: `.alert--default`, `.alert--success`, `.alert--warning`, `.alert--error`, `.alert--info`, `.alert--accent`
Features:
- Dismissible: Add a button with `.alert__close`
- With Action: Add a `.btn` inside `.alert`

### Modals
Structure: `.modal-overlay` > `.modal`
Behavior: Use `openModal('id')` and `closeModal('id')` (global functions needed in script file or inline).
*Note: Currently `onclick` handlers assume global functions are present or will be added.*
