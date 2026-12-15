# Gallery audit, 15 December 2026

The starting revision was 12da2e6. Its 1,522 gallery entries included 18 source-only slots and 1,504 image slots using 1,493 distinct paths. Group photographs can appear under multiple cars.

## Image checks

We fetched the remote files, decoded responses with Pillow, grouped identical bytes by SHA-256 and visually checked the repeated ECR image. We also checked the retained local JPEG and decoded all 503 source-index thumbnails. The thumbnail check covers images only, not every linked vehicle page.

Forty ECR URLs across ten records returned a 2048 × 2080 login graphic with digest `2eddaebb4b640ba96e18955bf735f73bc3e1069d7e01ddf2ef0defaf18a25983`. Seven records had no other photos. Eight affected covers now use the public preview matched by record ID and source URL. Two other galleries retained working covers. ECR-142798 gained its first preview. The browser uses the host, gallery path and dimensions as a fallback heuristic because cross-origin image bytes are unavailable to the page.

Eleven additional photographs cover Palm Beach No. 23, the Villa d’Este auction preview and the Las Vegas display. The resulting 1,502 entries cover 125 records, including 18 source-only entries. These figures count references, not distinct images or confirmed allocations.

Three external images remained unverified after retries. Keep their source pages and recheck before removing them.

| Record | Image host |
| --- | --- |
| SP3-CHARLES-LECLERC | i0.statig.com.br |
| SP3-TIRIAC-316193 | www.auto-bild.ro |
| SP3-ARANCIO-3-STRATI-GALLERY | media.carpaints.co |

## Source checks

The catalog now includes all 13 previously uncatalogued or new photograph pages. Run `python3 scripts/audit_links.py` to repeat the catalog check. Of 372 URLs, 333 responded successfully and 39 returned access restrictions. Two Broad Arrow pages answered HEAD with 404 and GET with 200. These checks establish response status only. They do not prove attribution, permission, vehicle identity or availability in every region.
