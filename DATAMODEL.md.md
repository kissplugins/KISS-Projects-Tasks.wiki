# Data Model for KISS Project & Task Time Tracker

This document outlines the complete data structure for the KISS Project & Task Time Tracker plugin. It covers the WordPress Custom Post Types (CPTs), custom taxonomies, and the specific custom fields managed by Advanced Custom Fields (ACF) Pro.

## 1. Core WordPress Structures

The plugin is built around a standard WordPress architecture, leveraging a central Custom Post Type and several taxonomies to organize data.

### 1.1. Custom Post Type (CPT)

The entire system revolves around a single CPT which represents an individual work item.

* **`project_task`**: This is the central entity for any task being tracked.
    * **Standard Fields Used**:
        * `post_title`: The primary name or summary of the task.
        * `post_content`: Detailed description, notes, or links related to the task. This content is displayed in the "Notes" column on reports.
        * `post_author`: The WordPress user who originally created the task post.
    * **Source**: Defined in `src/Plugin.php` within the `register_post_type()` method.

### 1.2. Custom Taxonomies

Three custom taxonomies are used to categorize and filter tasks.

* **`client`**: A hierarchical taxonomy to associate tasks with a specific client.
* **`project`**: A hierarchical taxonomy to group tasks under a specific project. A project is typically associated with a client.
* **`task_status`**: A hierarchical taxonomy to define the current state of a task (e.g., "Not Started", "In Progress", "Completed").
* **Source**: All taxonomies are defined in `src/Plugin.php` within the `register_taxonomies()` method.

### 1.3. Post Metadata

Standard WordPress post meta is used to store the task's assignee.

* **`ptt_assignee`**: Stores the WordPress User ID of the person assigned to the task. This is distinct from `post_author`, as one user can create a task and assign it to another.
* **Source**: Handled in `legacy-core.php` via `ptt_add_assignee_meta_box_setup()` and its related save functions.

### 1.4. User Metadata

Custom fields are added to the WordPress user profile for potential integrations.

* **`slack_username`**: The user's Slack handle.
* **`slack_user_id`**: The user's unique Slack User ID.
* **Source**: Defined in `legacy-core.php` via `ptt_add_user_profile_fields()`.

## 2. Advanced Custom Fields (ACF) Data

ACF Pro is used to manage all the detailed data for tasks, projects, and the core time-tracking sessions.

### 2.1. Principle: Single Source of Truth

As of version 2.2.14, the plugin has adopted a "Single Source of Truth" model for time tracking. All timer data is stored exclusively within the **`sessions` repeater field**. Older, parent-level timer fields have been deprecated and a data migration tool is provided to move legacy data into the session format.

### 2.2. Task Fields

These fields are attached to the `project_task` CPT.

* **ACF Group Key**: `group_ptt_task_fields`
* **Source**: Defined in `src/Integration/ACF/FieldGroups.php`.

| Field Key                          | Field Name                 | Type               | Description                                                                                             |
| ---------------------------------- | -------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------- |
| `field_ptt_task_max_budget`        | `task_max_budget`          | `number`           | The maximum number of hours budgeted for this specific task.                                            |
| `field_ptt_task_deadline`          | `task_deadline`            | `date_time_picker` | The deadline for the task. Stored as a `Y-m-d H:i:s` string.                                            |
| `field_ptt_total_duration_display` | `total_duration_display`   | `text`             | A **read-only** field that displays the sum of all session durations for this task.                     |
| `field_ptt_sessions`               | `sessions`                 | `repeater`         | The core of the time tracking system. Contains a list of all work sessions for the task (see below). |

### 2.3. Session Sub-Fields (within `sessions` repeater)

Each row in the `sessions` repeater represents a single, distinct work session.

| Field Key                               | Field Name                      | Type               | Description                                                                                                                               |
| --------------------------------------- | ------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `field_ptt_session_title`               | `session_title`                 | `text`             | A descriptive title for the work session (e.g., "Initial research").                                                                      |
| `field_ptt_session_notes`               | `session_notes`                 | `textarea`         | Detailed notes specific to this work session.                                                                                             |
| `field_ptt_session_start_time`          | `session_start_time`            | `date_time_picker` | The start time of the session. Stored as a `Y-m-d H:i:s` string in **UTC**.                                                               |
| `field_ptt_session_stop_time`           | `session_stop_time`             | `date_time_picker` | The end time of the session. Stored as a `Y-m-d H:i:s` string in **UTC**. An empty value indicates the timer is currently running.      |
| `field_ptt_session_manual_override`     | `session_manual_override`       | `true_false`       | A toggle to enable manual time entry.                                                                                                     |
| `field_ptt_session_manual_duration`     | `session_manual_duration`       | `number`           | If `manual_override` is true, this field stores the duration in decimal hours (e.g., `1.5`).                                             |
| `field_ptt_session_calculated_duration` | `session_calculated_duration`   | `text`             | A **read-only** field that stores the calculated duration of the session in decimal hours. This is updated automatically when a timer is stopped. |
| `field_ptt_session_timer_controls`      | `session_timer_controls`        | `message`          | A placeholder field where the JavaScript injects the Start/Stop timer UI. It does not store any data.                                     |

### 2.4. Project Fields

These fields are attached to the `project` taxonomy terms.

* **ACF Group Key**: `group_ptt_project_fields`
* **Source**: Defined in `src/Integration/ACF/FieldGroups.php`.

| Field Key                      | Field Name             | Type               | Description                                                                |
| ------------------------------ | ---------------------- | ------------------ | -------------------------------------------------------------------------- |
| `field_ptt_project_max_budget` | `project_max_budget`   | `number`           | The maximum number of hours budgeted for the entire project.               |
| `field_ptt_project_deadline`   | `project_deadline`     | `date_time_picker` | The deadline for the entire project. Stored as a `Y-m-d H:i:s` string. |

## 3. Data Relationships Diagram

```
[WordPress User]
       |
       | 1..* (Assigned via ptt_assignee meta)
       |
[project_task CPT] -- 1..* --> [Session (ACF Repeater Row)]
       |                            |
       |                            +-- session_start_time (UTC)
       |                            +-- session_stop_time (UTC)
       |                            +-- session_manual_duration
       |
       +-- 1 (Categorized by) --> [client Taxonomy]
       |
       +-- 1 (Categorized by) --> [project Taxonomy] -- 0..1 --> [Project Budget (ACF Field)]
       |
       +-- 1 (Categorized by) --> [task_status Taxonomy]
