---
name: mlclustering
description: Workflow and ML judgment playbook for analyzing CSV datasets, clustering, classification, regression, time-series forecasting, preprocessing, building visual scikit-learn pipelines, and exporting reproducible Python code or .joblib models via the mlclustering.com MCP server. Load when a user asks to analyze a CSV, train or benchmark models, segment customers, forecast a series, inspect workspace jobs, or build/export an mlclustering.com pipeline.
---

# mlclustering.com MCP Playbook

Use this playbook to choose the right tool path, handle CSVs cleanly, interpret ML guardrails honestly, and deliver reproducible artifacts backed by `mlclustering.com`.

## 1. Which Tool Path?

Pick the shortest path that fits the user's goal:

- **Standard tabular goal** ("predict churn", "segment customers", "compare models", "forecast monthly sales")
  1. `upload_dataset` (if not already uploaded) -> receive `dataset_id`
  2. `inspect_dataset` -> confirm columns, types, missingness, and target/ID candidates
  3. `run_recipe` (`clean_and_train`, `clean_and_cluster`, `benchmark_models`, or `clean_and_forecast`)
  4. `predict_dataset` -> score new raw tabular rows against a saved job (replays categorical OneHotEncoding, auto-dropped columns, and imputation automatically)
- **Custom feature engineering or reusable cleaning script**
  - `preprocess_profile_dataset` -> `preprocess_apply_chain` -> `preprocess_export_python`
- **Visual multi-branch DAG or editing a pipeline**
  - `list_blueprints` (to start from one of the 6 proven workflows) or `search_patterns` -> `validate_pipeline_json` / `simulate_canvas_plan` -> `run_pipeline_json` -> `export_pipeline_python`
- **Workspace discovery (finding prior runs)**
  - `list_jobs` (`kind: "all" | "jobs" | "pipelines"`) to inspect recent standalone ML jobs and saved visual pipeline runs with their `dashboardLinks`.
  - `list_datasets` to recover persistent `dataset_id` values uploaded earlier from MCP or `/dashboard/library?tab=datasets`.
- **One-off algorithm run with exact hyperparameters**
  - `standalone_run_*` (available when `MCP_TOOLS_TIER=extended` is enabled; otherwise prefer `train_dataset` or `run_recipe`).

## 2. Dataset & Remote CSV Handling

- **Upload once, reuse `dataset_id`:** Call `upload_dataset` with `csv_url` (preferred for hosted HTTP MCP, 15s timeout, 16 MiB cap), `csv_text`, or `csv_base64`. Never re-send raw CSV bytes across subsequent calls when you already have a `dataset_id`.
- **Persistent datasets across sessions:** When the MCP connection is signed in, `upload_dataset` persists the CSV to the user's Asset Library (`POST /api/datasets`) unless `persist: false`. Call `list_datasets` to recover those ids in a later session. Users can also upload on `/dashboard/library?tab=datasets` and paste the **Copy ID** value as `dataset_id`.
- **Session-only fallback:** Unsigned uploads, `persist: false`, or a persist failure keep the CSV in the 60-minute in-memory store. If a session `dataset_id` expires, re-upload via `upload_dataset`.
- **Confirm ambiguous columns before training:** After `inspect_dataset`, verify the target column and flag obvious ID, timestamp, or post-outcome columns before calling `train_dataset` or `run_recipe`.
- **Anomaly detection:** `train_dataset` with `family: "anomaly"` and `algorithm` one of `isolation-forest`, `local-outlier-factor`, `one-class-svm`, `elliptic-envelope`, `ecod`, `hbos`. Pass `order_mode`, `time_column`, and `series_id_column` when the table is ordered. The result is a compact summary with sampled scores and flagged rows, not the full table. Anomaly fits are not saved to the Asset Library.
- **Save trained models to the Asset Library:** On `train_dataset`, pass `save_to_library: true` and an optional `model_name` to store classification, regression, clustering, or dimensionality-reduction artifacts at `/dashboard/library?tab=models` for **Score New CSV** and pipeline **My Models** reuse. Time-series jobs do not save a Library artifact.
- **Scoring new rows:** Pass raw tabular rows directly to `predict_dataset` with the saved `jobId`; do not manually one-hot encode or strip dropped columns unless the job predates raw replay.

## 3. ML Guardrail Playbook

The server runs automated leakage, duplicate-predictor, and small-sample checks. **Never celebrate a headline score blindly.**

- **Always check warnings first:** If `has_warnings: true` or `warnings` is non-empty, surface every warning clearly to the user.
- **Target leakage & duplicates:** When `excludedLeakageColumns` or `droppedDuplicateColumns` is non-empty, name the exact columns that were dropped and explain why they were excluded.
- **Suspiciously perfect metrics:** When `accuracy >= 0.995` or `r2 >= 0.999`, treat it as a red flag for leakage, target encoding, or trivial splits until verified.
- **Small hold-out or optimistic evaluation:** When `n_test < 100` or `optimistic: true`, explicitly caution that the hold-out variance is high and recommend cross-validation or more data.
- **Clustering target holdout:** If a label column was held out during `clean_and_cluster`, state clearly that clusters were fit unsupervised without the target.
- **Context hygiene (`summary` default):** Keep `detail: "summary"` by default. Only request `detail: "full"` when the user specifically asks for a field listed in `omittedFields`.

## 4. Async Jobs & Polling

- **Visual pipelines (`run_pipeline_json`):** Requires `confirm: true`. Pass `waitForCompletion: true` for short/medium runs, or poll the returned `taskId` with `get_pipeline_run_result` until `status` is `SUCCESS`, `FAILURE`, or `REVOKED`.
- **Standalone jobs (`train_dataset` / `standalone_run_*`):** If a response returns `pollWith: "standalone_get_result"` and a `task_id`, poll `standalone_get_result` until completion.
- **Never loop blindly:** If a task times out or fails, report the `taskId` and error details rather than retrying mutations silently.

## 5. Reproducible Delivery Checklist

At the end of a modeling or pipeline workflow, proactively offer the user the concrete artifacts produced:

1. **Web handoff (`dashboardLinks`):** Share `dashboardLinks.webPage` (or `dashboardLinks.canvas` for pipelines) so the user can inspect interactive charts, ROC/PR curves, confusion matrices, and node diagnostics while signed in on `mlclustering.com`. When `save_to_library` succeeds, also share `savedModel.libraryUrl` (`/dashboard/library?tab=models`).
2. **Reproducible Python code:** Offer `export_pipeline_python` (after a successful `run_pipeline_json`) or `preprocess_export_python` (for preprocessing chains).
3. **Fitted model artifact:** For classification, regression, clustering, and dimensionality reduction jobs, offer `standalone_export_joblib` with `delivery: "download_url"` (15-minute signed GCS URL). Note that `.joblib` export is not available for preprocessing or time-series jobs.
4. **Blueprint shortcut:** When a user's goal matches one of the 6 standard workflows (customer segmentation, telco churn, telco segmentation, online retail, credit card fraud, density clustering), share the matching `url` and `canvasUrl` from `list_blueprints`.
