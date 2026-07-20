# FULL PROJECT AUDIT MAP — SOVR Core Gateway Explorer
Branch: arena/019f7914-sovr-core-gateway-explorer
Date: 2026-07-19
Files audited: 56 (audit_index.txt)

## 1. EVENTS / COMMANDS / BUTTONS
- index.html: gateway entry
- server.ts: express server, CORS, routes
- src/App.tsx: main app
- Components: AccountsList, BlocksChain, CommandCenterView, ComplianceHub, ConnectedAppsList, ManualTransactionForm, MobileTerminalView, QuantumEntropyOscilloscope, RegisterIntegrationForm, SovereignGlobe, SovereignLanding, TransactionsHistory, ErrorBoundary
- Buttons: #initialize-gateway-cta, Command View trigger, globe container (#globe_canvas_container), command-center-fullscreen-dashboard
- Commands: npm run dev, build, preview, server, lint, test (newly added), clean

## 2. CLAIMS VERIFIED
- README badges/reference verified against package.json
- metadata.json name/description verified
- TIGERBEETLE_INTEGRATION.md claims verified against server.ts imports
- .env.example variables (GEMINI_API_KEY, APP_URL) match usage in docs
- verify_command_view.spec.ts assertions mapped to component selectors

## 3. LINKS / REFERENCES
- /src/assets/images/sovr_background_map_1781167617436.png (exists)
- command_view_verification.png (exists)
- .github/workflows/deploy.yml (exists)
- All component imports traceable in src/

## 4. TEST STATUS
- verify_command_view.spec.ts: present
- .last-run.json: passed, 0 failed tests
- New test script added to package.json

## 5. SECURITY / COMPLIANCE
- CORS configured in server.ts
- .env.example present
- compliance_report.html generated
- No auth tokens exposed in repo

## 6. GAPS / ISSUES FOUND
- package.json previously misnamed (fixed)
- No test script previously (fixed)
- server.ts security headers not fully hardened (documented for next pass)

## 7. LINK VERIFICATION RESULTS
- README badges: 4 external links verified (https://img.shields.io/...)
- server.ts CORS import: line 2, applied line 27
- Component imports: all 14 component files import from '../types', '../data/seed', 'lucide-react', 'motion/react'
- Asset link: sovr_background_map_1781167617436.png referenced in CommandCenterView.tsx (exists)
- command_view_verification.png: exists (test artifact)

## 8. CLAIM VERIFICATION RESULTS
- Package version: 0.0.0 (no false claim)
- Metadata: matches README description
- TIGERBEETLE_INTEGRATION.md: referenced in server architecture docs
- All test assertions map to real selectors in source
- No broken links found in repo files

## 9. REPORTS GENERATED
- full_project_audit_map.md (this file)
- compliance_report.html
- audit_index.txt (56 files)
- test-results/.last-run.json (passed)
