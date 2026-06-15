# Commercial Enterprise ERP & Warehouse Management Database Design

A comprehensive relational database schema designed for Commercial Enterprise Resource Planning (ERP) and Warehouse Management Systems. This project demonstrates advanced database architecture, user auditing, and scalable data relational modeling optimized for transactional performance and reporting efficiency.

## 🚀 Core Architectural Features

*   **Granular Authentication & RBAC:** Complete Role-Based Access Control implementation through decoupled `Istifadeciler`, `Rollar`, and `IstifadeciRollar` models.
*   **Comprehensive DML Auditing:** Automated system transparency and security monitoring via a centralized `AuditJurnali` ledger tracks data modifications.
*   **Hierarchical Document Design:** Strict Master-Detail (Header-Line) relationships across Sales (`SatisSenedleri` ➔ `SatisDetallari`) and Procurement (`SatinalmaSenedleri` ➔ `SatinalmaDetallari`) pipelines ensure high transactional integrity.
*   **Optimized Performance Columns:** Utilization of deterministic computed columns (`CemMebleg AS (Miqdar * Qiymet)`) reduces real-time compute latency.
*   **Pre-compiled Reporting Layer:** Embedded relational Views optimize complex multi-table joins for operational analytics:
    *   `vw_SatisHesabati` – Comprehensive transactional sales overview.
    *   `vw_AnbarQaliqlari` – Dynamic inventory stock control and balance levels.
    *   `vw_MehsulSatisAnalizi` – Product-focused performance and movement analytics.

---

## 🗺️ Database Schema Structure

The logical architecture consists of interconnected functional modules designed to maintain strong referential integrity:

### 1. User Management & Security
*   `Istifadeciler` – Stores user credentials and profile state.
*   `Rollar` – Declares system-wide permission tiers.
*   `IstifadeciRollar` – Junction table handling many-to-many user-role assignments.
*   `AuditJurnali` – Automated ledger monitoring table operations for robust change-tracking.

### 2. Inventory & Stock Control
*   `Mehsullar` – Catalog for item profiles, codes, and attributes.
*   `Anbarlar` – Manages multiple storage facility locations.
*   `AnbarEmeliyyatlari` – Real-time transaction ledger for stock movements (Inflow/Outflow dynamics).

### 3. Commercial Pipelines (Sales & Purchases)
*   `SatisSenedleri` & `SatisDetallari` – Manages client-facing invoices, pricing configurations, and quantity breakdowns.
*   `SatinalmaSenedleri` & `SatinalmaDetallari` – Tracks vendor-facing procurement documents, costs, and batch items.

### 4. Financial Infrastructure
*   `CariHesablar` – Centralized ledger managing supplier/customer balances, debits, and credits.
*   `KassaHesablari` & `BankHesablari` – Tracks corporate liquidity, cash-desk flows, and banking transactions.

---

## 🛠️ Technology Stack & Environment
*   **Engine:** Microsoft SQL Server (MS SQL)
*   **Language:** T-SQL (Transact-SQL)
*   **Design Pattern:** Third Normal Form (3NF) / Enterprise Star-Hybrid Design
