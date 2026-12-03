# Safe 3-Step Installation Guide (Zero Password · Duplicate Theme Only)

You never need to share your Shopify password, grant staff access, or touch your live store until you have visually inspected and speed-tested the section yourself.

---

## Step 1 — Make a Safe Copy of Your Theme (15 seconds)
1. In your Shopify Admin, go to **Online Store → Themes**.
2. Next to your live theme, click the **`...` (three dots)** button → **Duplicate**.
3. Wait ~10 seconds for the copy to appear under *Theme library*, then rename it (e.g. `Speed Test - Native Liquid`).
> **Your live store is 100% untouched** while you work inside this duplicate copy.

---

## Step 2 — Paste the `.liquid` Section File (30 seconds)
1. On the **Duplicate Theme** (not your live theme), click **`...` → Edit code**.
2. In the left sidebar, open the **`Sections`** folder → click **Add a new section**.
3. Type the filename **WITHOUT `.liquid`** (Shopify adds `.liquid` automatically):
   - Example: type `lt-speed-hero` (or `lt-native-fbt` / `lt-comparison-matrix`), then click **Done**.
4. **Important:** Shopify pre-fills a starter template inside the editor. Press **`Ctrl+A` (Windows) or `Cmd+A` (Mac)** and **Delete** all default text first, then paste the complete `.liquid` file.
5. Click **Save** (top right).

---

## Step 3 — Preview, Edit in Customizer & Speed-Test (60 seconds)
1. Click **Customize theme** on your **Duplicate Theme**.
2. On any page template, click **Add section** → select **`LT Speed Hero + Trust`** (or your custom section name).
3. Edit headlines, images, product selections, links, and colors visually in the standard Shopify sidebar — zero page-builder lock-in, zero monthly app bill.
4. Click **Save**, then on your Duplicate Theme click **`...` → Preview** to inspect mobile layout and run Google PageSpeed / Lighthouse against your old Replo/PageFly/Rebuy page.
5. **Only click Publish** when you are 100% satisfied. To undo at any time, simply delete the test section file from the Duplicate Theme.
