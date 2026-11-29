# Penguin Path — Static Terms & Privacy Website

This folder contains a self-contained static website (`index.html`, `privacy-policy.html`, `terms-of-service.html`, `style.css`) ready to host for free on **GitHub Pages**.

## Metadata Configured
- **Game Name:** Penguin Path
- **Package ID:** `com.funmintgames.penguinpath`
- **Developer / Publisher:** Funmint Games
- **Support Email:** `funmintgames@gmail.com`

## Files Included
- `index.html` — Landing page linking to Privacy Policy & Terms of Service
- `privacy-policy.html` — Privacy Policy (AdMob, Google UMP EEA/GDPR Consent, Firebase, Google Play Billing)
- `terms-of-service.html` — Terms of Service
- `style.css` — Clean, mobile-friendly styling

## How to Host on GitHub Pages
1. Create a new public GitHub repository (for example: `penguin-path-legal`).
2. Upload the **contents** of this `Website_TermsAndPrivacy/` folder (`index.html`, `privacy-policy.html`, `terms-of-service.html`, `style.css`) to the **root** of the `main` branch.
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Click **Save**.
5. Wait ~1–2 minutes for GitHub Pages to publish your URL, e.g.:
   `https://<your-github-username>.github.io/penguin-path-legal/`
6. Paste that URL into **SettingsPopupController → `_termsPolicyUrl`** on the Settings Popup in `Assets/Scenes/Gameplay.unity` (or update the default in `Assets/Scripts/StepEscape/UI/SettingsPopupController.cs`), and also paste `.../privacy-policy.html` into Google Play Console / AdMob App Privacy settings.
