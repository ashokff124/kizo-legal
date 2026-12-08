KIZO LEGAL PAGES - GITHUB PAGES

Upload the contents of this folder to the ROOT of the new kizo-legal repository on the main branch.
Keep this structure:
  index.html
  privacy-policy/index.html
  delete-account/index.html

Then open repository Settings > Pages:
  Source: Deploy from a branch
  Branch: main
  Folder: / (root)
Save and wait for GitHub Pages deployment.

Expected URLs (after Pages is enabled and deployment succeeds):
  https://ashokff124.github.io/kizo-legal/
  https://ashokff124.github.io/kizo-legal/privacy-policy/
  https://ashokff124.github.io/kizo-legal/delete-account/

IMPORTANT:
- These pages are static information pages. The delete page currently submits a deletion request by email; it does NOT automatically delete Appwrite accounts or data.
- Before public launch, verify the privacy policy against the exact production data practices, age policy, retention schedule, and OpenAI/Appwrite contractual settings.
- Replace the support email if KIZO uses a different official address.
