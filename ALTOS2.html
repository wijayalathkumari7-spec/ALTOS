<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Publish Posts & Ads</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --ad-accent: #f59e0b;
      --ad-bg: #fffbeb;
      --border: #e5e7eb;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      padding: 2rem 1rem;
    }

    .container {
      max-width: 720px;
      margin: 0 auto;
    }

    header {
      margin-bottom: 1.5rem;
      text-align: center;
    }

    header h1 {
      font-size: 1.75rem;
      margin-bottom: 0.25rem;
    }

    header p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.25rem;
      margin-bottom: 1.5rem;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
    }

    .tabs {
      display: flex;
      gap: 0.5rem;
      margin-bottom: 1rem;
    }

    .tab-btn {
      flex: 1;
      padding: 0.6rem;
      border: 1px solid var(--border);
      background: #f9fafb;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      color: var(--muted);
    }

    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .form-group {
      margin-bottom: 0.9rem;
    }

    label {
      display: block;
      font-size: 0.875rem;
      font-weight: 600;
      margin-bottom: 0.35rem;
    }

    input[type="text"],
    input[type="url"],
    input[type="number"],
    textarea {
      width: 100%;
      padding: 0.6rem 0.75rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.95rem;
    }

    textarea {
      min-height: 90px;
      resize: vertical;
    }

    .ad-fields {
      display: none;
      grid-template-columns: 1fr 1fr;
      gap: 0.75rem;
    }

    .ad-fields.visible {
      display: grid;
    }

    .submit-btn {
      width: 100%;
      padding: 0.75rem;
      background: var(--primary);
      color: #fff;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
    }

    .submit-btn:hover {
      background: var(--primary-hover);
    }

    .filters {
      display: flex;
      gap: 0.5rem;
      margin-bottom: 1rem;
    }

    .filter-btn {
      padding: 0.4rem 0.9rem;
      border: 1px solid var(--border);
      background: #fff;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.85rem;
    }

    .filter-btn.active {
      background: var(--text);
      color: #fff;
      border-color: var(--text);
    }

    .feed-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.25rem;
      margin-bottom: 1rem;
    }

    .feed-item.ad {
      background: var(--ad-bg);
      border-color: var(--ad-accent);
    }

    .item-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.5rem;
    }

    .badge {
      font-size: 0.75rem;
      font-weight: 700;
      padding: 0.2rem 0.55rem;
      border-radius: 999px;
      text-transform: uppercase;
    }

    .badge.post {
      background: #dbeafe;
      color: #1e40af;
    }

    .badge.ad {
      background: #fef3c7;
      color: #92400e;
    }

    .item-title {
      font-size: 1.15rem;
      margin-bottom: 0.4rem;
    }

    .item-body {
      color: #374151;
      line-height: 1.5;
      margin-bottom: 0.75rem;
      white-space: pre-wrap;
    }

    .item-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .ad-cta {
      display: inline-block;
      margin-top: 0.5rem;
      padding: 0.45rem 0.9rem;
      background: var(--ad-accent);
      color: #fff;
      text-decoration: none;
      border-radius: 6px;
      font-weight: 600;
      font-size: 0.875rem;
    }

    .delete-btn {
      background: none;
      border: none;
      color: #dc2626;
      cursor: pointer;
      font-size: 0.85rem;
    }

    .empty {
      text-align: center;
      color: var(--muted);
      padding: 2rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Posts & Ads Board</h1>
      <p>Publish regular posts or sponsored advertisements in one place.</p>
    </header>

    <!-- Composer -->
    <section class="card">
      <div class="tabs">
        <button type="button" class="tab-btn active" data-type="post">New Post</button>
        <button type="button" class="tab-btn" data-type="ad">New Ad</button>
      </div>

      <form id="publishForm">
        <div class="form-group">
          <label for="title">Title</label>
          <input type="text" id="title" placeholder="Enter a headline..." required />
        </div>

        <div class="form-group">
          <label for="content">Description</label>
          <textarea id="content" placeholder="Write your post or ad details..." required></textarea>
        </div>

        <div class="ad-fields" id="adFields">
          <div class="form-group">
            <label for="price">Price / Offer (Optional)</label>
            <input type="text" id="price" placeholder="e.g. $49 or 20% OFF" />
          </div>
          <div class="form-group">
            <label for="link">Call-to-Action URL</label>
            <input type="url" id="link" placeholder="https://example.com" />
          </div>
        </div>

        <button type="submit" class="submit-btn" id="submitBtn">Publish Post</button>
      </form>
    </section>

    <!-- Filters -->
    <div class="filters">
      <button type="button" class="filter-btn active" data-filter="all">All</button>
      <button type="button" class="filter-btn" data-filter="post">Posts</button>
      <button type="button" class="filter-btn" data-filter="ad">Ads</button>
    </div>

    <!-- Feed -->
    <section id="feed"></section>
  </div>

  <script>
    const STORAGE_KEY = "posts_and_ads_items";
    let currentType = "post";
    let currentFilter = "all";

    let items = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [
      {
        id: 1,
        type: "post",
        title: "Welcome to the Board",
        content: "Use the form above to publish your first post or advertisement.",
        createdAt: new Date().toLocaleString()
      },
      {
        id: 2,
        type: "ad",
        title: "Summer Sale — Save 25%",
        content: "Upgrade your workspace accessories with our limited-time discount.",
        price: "25% OFF",
        link: "https://example.com",
        createdAt: new Date().toLocaleString()
      }
    ];

    const tabButtons = document.querySelectorAll(".tab-btn");
    const filterButtons = document.querySelectorAll(".filter-btn");
    const adFields = document.getElementById("adFields");
    const submitBtn = document.getElementById("submitBtn");
    const form = document.getElementById("publishForm");
    const feed = document.getElementById("feed");

    // Switch between Post and Ad composer
    tabButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        tabButtons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        currentType = btn.dataset.type;

        if (currentType === "ad") {
          adFields.classList.add("visible");
          submitBtn.textContent = "Publish Ad";
        } else {
          adFields.classList.remove("visible");
          submitBtn.textContent = "Publish Post";
        }
      });
    });

    // Filter feed
    filterButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        filterButtons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        currentFilter = btn.dataset.filter;
        renderFeed();
      });
    });

    // Publish new item
    form.addEventListener("submit", (e) => {
      e.preventDefault();

      const newItem = {
        id: Date.now(),
        type: currentType,
        title: document.getElementById("title").value.trim(),
        content: document.getElementById("content").value.trim(),
        createdAt: new Date().toLocaleString()
      };

      if (currentType === "ad") {
        newItem.price = document.getElementById("price").value.trim();
        newItem.link = document.getElementById("link").value.trim();
      }

      items.unshift(newItem);
      saveAndRender();
      form.reset();
    });

    function deleteItem(id) {
      items = items.filter((item) => item.id !== id);
      saveAndRender();
    }

    function saveAndRender() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
      renderFeed();
    }

    function escapeHtml(text) {
      const div = document.createElement("div");
      div.textContent = text;
      return div.innerHTML;
    }

    function renderFeed() {
      const filtered = items.filter((item) =>
        currentFilter === "all" ? true : item.type === currentFilter
      );

      if (filtered.length === 0) {
        feed.innerHTML = `<div class="empty">No items to display yet.</div>`;
        return;
      }

      feed.innerHTML = filtered
        .map(
          (item) => `
        <article class="feed-item ${item.type}">
          <div class="item-header">
            <span class="badge ${item.type}">${item.type === "ad" ? "Sponsored Ad" : "Post"}</span>
            <button type="button" class="delete-btn" onclick="deleteItem(${item.id})">Delete</button>
          </div>
          <h2 class="item-title">${escapeHtml(item.title)}</h2>
          <p class="item-body">${escapeHtml(item.content)}</p>
          ${
            item.type === "ad" && (item.price || item.link)
              ? `<div>
                  ${item.price ? `<strong>${escapeHtml(item.price)}</strong><br/>` : ""}
                  ${item.link ? `<a class="ad-cta" href="${escapeHtml(item.link)}" target="_blank" rel="noopener noreferrer">Learn More</a>` : ""}
                </div>`
              : ""
          }
          <div class="item-meta" style="margin-top: 0.75rem;">
            <span>Published: ${escapeHtml(item.createdAt)}</span>
          </div>
        </article>
      `
        )
        .join("");
    }

    renderFeed();
  </script>
</body>
</html>
