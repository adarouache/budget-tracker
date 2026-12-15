Ahmed's Expense Tracker

A responsive personal finance and expense tracking web application built with vanilla HTML, CSS, and JavaScript. It allows users to log income and expenses, filter transaction history, visualize spending breakdowns with interactive charts, and switch between light and dark themes.

Features

• Transaction Management: Add, edit, and delete income and expense entries with real-time balance, income, and expense calculations.
• Persistent Storage: Automatically saves all transaction data to the browser's localStorage so data persists across page reloads.
• Interactive Data Visualization: Dynamic doughnut chart powered by Chart.js showing category-level spending breakdowns with custom percentage tooltips.
• Filtering & Sorting: Filter transactions by category or type (Income/Expense) and automatically sort entries chronologically.
• Dark / Light Theme Toggle: Smooth CSS variable-based theme switching that dynamically updates chart legend colors.
• Responsive Design: Adapts cleanly across desktop, tablet, and mobile viewports using CSS Grid and Flexbox.

Tech Stack

• Frontend: HTML5, CSS3 (Custom Properties, Grid, Flexbox), Vanilla JavaScript (ES6+)
• Libraries: Chart.js (v3.8.0), Font Awesome



Challenges, Bugs & What I Learned

Building this project from scratch involved debugging several real-world JavaScript, DOM, and performance issues:

1. JavaScript Syntax & Scope Debugging

• The Issue: Early versions of script.js failed to execute completely due to unclosed event listener blocks, a missing comma inside object literals, and closing renderChart() prematurely—leaving chart configuration variables out of scope.
• The Fix: Traced execution flow line by line, properly scoped block closures, and verified console output to ensure clean script initialization.

2. DOM ID & Function Naming Alignment

• The Issue: Clicking "Clear All" or updating total expenses caused runtime null reference errors because of subtle naming mismatches between HTML and JavaScript (totalExpenses vs. totalExpense, clearAllBtn vs. clearBtn, and renderAll() vs. renderAllTransactions()). Also caught an autocomplete typo (filterCategory.ariaValueMax instead of filterCategory.value) that broke category filtering.
• The Fix: Standardized naming conventions across index.html and script.js and verified every getElementById reference against the DOM.

3. State Synchronization & UX Edge Cases

• The Issue: Adding or updating a transaction saved data to localStorage but didn't immediately refresh the UI. Additionally, an inverted condition (!e.target.closest('.add-form')) prevented pressing Enter inside the form from submitting, and deleting an item while editing left stale data in the input fields.
• The Fix: Triggered renderAll() immediately after state mutations, corrected keyboard event delegation with e.preventDefault(), and reset the form state whenever an active item is deleted.

4. Chart.js Customization & Tooltips

• The Issue: Needed to display percentage breakdowns without cluttering a thin doughnut ring (cutout: '80%'), and ensure Chart.js options were structured properly (fixing casing on responsive: true and placing cutout at the root options level).
• The Fix: Implemented a custom tooltip.callbacks.label function to dynamically calculate and display both exact currency (£) and percentage values on hover.

5. Performance & Load Time Optimization

• The Issue: Initial page load was delayed because Chart.js was render-blocking in the <head> and the full Font Awesome bundle (all.min.css) downloaded unused brand and regular icon fonts.
• The Fix: Added preconnect hints for the CDN, switched to loading only fontawesome.min.css and solid.min.css, and moved Chart.js to the bottom of <body> so the UI renders immediately.



How to Run Locally

1. Clone or download this repository.
2. Open index.html in any modern web browser (no build tools or dependencies required).
