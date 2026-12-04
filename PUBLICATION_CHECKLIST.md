# Before publishing

- [ ] Obtain agreement from all team members and confirm course publication policy.
- [ ] Verify data provenance, license and redistribution rights, including source IDs and embedded HTML data/model. Confirm no personal data, credentials, restricted material or private identifiers in notebooks, their outputs or metadata.
- [ ] Add the v5 generator or authorized input files/retrieval instructions; the exact CSVs are missing. The draft ignores input CSVs by default.
- [ ] Fix stale text in the guardrail notebook: final interpretation checklist references 47.54% and 143 days; export cell references 143-day filenames and original historical 204–711 day splits; downside text cites 8,670 to 15,962 stockouts and incorrect category gains; supplemental last cell resets older configuration. Reconcile against the 365-day experiment and rerun.
- [ ] The stored main notebook outputs show test WAPE 54.277% vs 47.749%, fixed baseline vs tuned RF unmet demand 5,664 vs 12,710. Use consistent configurations and report trade-offs. Verify dashboard performance scope separately before comparing.
- [ ] Earlier archived notebook contains saved AssertionError, KeyError and NameError. Keep it privately or fix it; remove from the public release unless useful as documented development history.
- [ ] Run both notebooks from a clean kernel with correct inputs; record exact Python/package versions and verify regenerated outputs.
- [ ] Open the dashboard locally and test all demo flows; verify the deployed Pages/Netlify URL in an incognito window.
- [ ] Add the final model card, presentation (if permitted), contributors and data attribution; choose a code license only with team approval.
- [ ] Review all files together before changing visibility to public; tag the final release (e.g., v1.0.0).

The four uploaded source files were copied and renamed without code changes. No GitHub repository was created or published.
