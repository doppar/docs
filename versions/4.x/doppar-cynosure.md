---
title: Cynosure
description: Watch the queues, jobs and workers of a Doppar application on a dashboard, retry failed jobs, and get an email or chat message when something goes wrong.
meta:
  - name: keywords
    content: cynosure queue monitor dashboard workers failed jobs throughput wait time backlog alerts slack discord webhook guard retry pause
---

## Cynosure

Cynosure gives your [Doppar queues](/versions/4.x/doppar-queue) a live dashboard. See at a glance whether your jobs are running, waiting or failing, with graphs from the last hour to the last 30 days. When a job fails, open the full error, fix the cause and retry it from the browser. You can also pause a queue, clear it or restart its workers.

You don't have to keep the page open. Cynosure alerts you by email, Slack, Discord or webhook when a queue slows down, jobs keep failing or no worker is running.

The dashboard is private until you decide who may open it. It works with the `database` and `redis` queue connections, and there is nothing to build. Workers save their numbers every few seconds instead of after every job, so busy queues stay fast.

![The Cynosure overview with the status of the queues, the number of jobs done and failed, and graphs of the last 24 hours](/cynosure-overview.png)

## Installation
You may install Cynosure via the composer require command:
```bash
composer require doppar/cynosure
```

Cynosure needs PHP 8.5 and version 4.3 or later of the queue package. Doppar [finds the launcher by itself](/versions/4.x/launchers#package-discovery), so there is nothing to register.

### Run the Migrations
Cynosure keeps its numbers in four tables. Publish the migrations of the package first:
```bash
php pool vendor:publish --launcher="Doppar\Cynosure\CynosureLauncher"
```

This also creates the config file `runtime/config/cynosure.php`. Then create the tables:
```bash
php pool migrate
```

If you upgraded the queue package from a version before 4.3, publish its new migrations too. The [upgrade guide](/versions/4.x/upgrade) explains how.

### Restart the Workers
Workers that were already running do not know about Cynosure yet. Ask them to stop after their current job, so that your process manager starts them again:
```bash
php pool queue:restart
```

From now on, every job they run is counted.

## Access
Nobody can open the dashboard until you say who may. This is true on every server, including your own computer. Access is decided by two [Guard](/versions/4.x/doppar-guard) abilities:

| Ability | Allows |
| --- | --- |
| `viewQueueMonitor` | Opening the dashboard |
| `manageQueueMonitor` | Retrying and deleting jobs, pausing and clearing queues, and restarting workers |

### Define Who Has Access
Define both abilities in the `launch` method of your `AppLauncher`. Visitors who are not logged in are always refused:
```php
use App\Models\User;
use Doppar\Authorizer\Support\Facades\Guard;

public function launch(): void
{
    Guard::define('viewQueueMonitor', function (User $user) {
        return $user->is_admin;
    });

    Guard::define('manageQueueMonitor', function (User $user) {
        return $user->is_admin;
    });
}
```

Now log in to your application and open `/cynosure`. The callbacks must return exactly `true`, so make sure a database column such as `is_admin` is cast to a boolean.

Someone with only `viewQueueMonitor` sees the same pages without the buttons. The `manageQueueMonitor` ability does nothing without `viewQueueMonitor`.

### Send Guests to the Login Page
Visitors who are not logged in see a "403 Forbidden" page. To send them to your login page instead, add your `auth` middleware in `runtime/config/cynosure.php`:
```php
'middleware' => ['auth'],
```

The abilities are still checked after the middleware.

## The Dashboard
The dashboard has five pages, which refresh every five seconds while they are visible:

| Page | What it shows |
| --- | --- |
| Overview | Whether your queues are healthy, jobs done and failed, run time and wait time, the state of each queue, the busiest job types, and the most common errors |
| Jobs | The jobs that ran most recently, with their result. You can search by job name or by the full id of a job |
| Failed jobs | Jobs that used up all their attempts, with the full error |
| Workers | The running workers, their current job and their memory use |
| Alerts | Open problems, and problems that were solved |

Use the "Live" button to pause the updates, and the switch in the sidebar to choose a light or dark theme.

### Reading the Overview
The overview goes back up to 30 days. Each number is compared with the same length of time before it, so with "24 hours" selected you see the change since the day before.

Choose a queue to see only its numbers, or click a job type to see how that one job is doing. Your choice is part of the address, so you can send the link to someone else.

Each queue also shows its speed over the last five minutes, and how long it takes to finish the waiting jobs at that speed. New jobs that arrive in the meantime are not part of this estimate.

### Waiting Jobs over Time
The "Waiting jobs" chart shows whether a queue is growing or shrinking. Its numbers are saved by the `cynosure:check` command, so the chart stays empty until you [schedule that command](#alerts).

### Job History
The overview counts every job. The Jobs page keeps a list, and on a busy queue that list would grow very quickly. Each worker therefore adds at most 60 finished jobs per minute to it. Failed jobs are always added.

You may change this number in `runtime/config/cynosure.php`:
```php
'history' => [
    'per_minute' => 200,
],
```

Cynosure never shows or stores the data inside a job, because it may hold private details. Error messages are shown as they are, so keep passwords and similar data out of your exceptions.

### Retrying Failed Jobs
A retried job goes back to its queue with a fresh set of attempts, just like with the [`queue:retry`](/versions/4.x/doppar-queue#retry-failed-jobs) command. "Retry all" and "Delete all" follow the queue you selected. The button next to an error on the overview retries every failed job of that job type. They work through the list in small steps, so keep the page open until it says how many jobs were changed.

### Pausing a Queue
Workers finish their current job and then leave a paused queue alone. New jobs are kept, and run when you resume the queue. Paused queues do not cause alerts about waiting jobs.

### Clearing a Queue
Clearing deletes every job that waits in a queue, including the delayed ones. The jobs do not run and cannot be brought back, so the dashboard asks you to confirm first. A job that is running at that moment may finish, but it is not retried when it fails.

### Restarting Workers
Workers stop after their current job. Cynosure does not start new ones: that is the task of a process manager such as [Supervisor](/versions/4.x/doppar-queue#production-setup).

## Alerts
The `cynosure:check` command looks for problems. Add it to `App\Schedule\Schedule`, so that it runs every minute:
```php
public function schedule(Schedule $schedule): void
{
    $schedule->command('cynosure:check')->everyMinute()->noOverlap();
}
```

This needs a running [task scheduler](/versions/4.x/task-schedule). Use a cron entry for the scheduler rather than a queued job, because an alert about broken queues should not depend on a queue.

### Email Addresses
Add the addresses that should get the alerts to your `env.toml`, separated by commas:
```toml
CYNOSURE_ALERT_MAIL = "ops@example.com,dev@example.com"
```

Cynosure uses the [mail settings](/versions/4.x/mail) of your application. Set `APP_URL` as well, because the link to the dashboard in the email is made from it.

### Slack, Discord and Other Webhooks
Cynosure can post the same alerts to a chat channel. Create an incoming webhook in Slack or Discord and add its address to your `env.toml`. Separate more than one address with commas:
```toml
CYNOSURE_ALERT_WEBHOOK = "https://hooks.slack.com/services/..."
```

Any other address gets a JSON body with `text`, `title`, `message`, `rule`, `connection`, `queue`, `resolved` and `dashboard`. It must answer with a status between 200 and 299 within five seconds. Keep these addresses secret, because anyone who has one can post to your channel.

### Reminders
You get one message when a problem starts and one when it is solved. If the problem stays, a reminder follows every 60 minutes. Change `remind_after` in the config file to use another number of minutes, or set it to `0` for no reminders.

When none of your addresses could be reached about a problem, Cynosure tries again at the next check.

### Rules
The rules are in the `alerts.rules` part of the config file. Set a rule to `null` to turn it off:

| Rule | Default | Alerts when |
| --- | --- | --- |
| `wait_time` | `300` | The next job of a queue has been waiting for this many seconds |
| `waiting_jobs` | `null` | This many jobs are ready to run in a queue |
| `failed_jobs` | `10` | This many jobs of a queue failed within `failed_minutes` |
| `failed_minutes` | `5` | The number of minutes that `failed_jobs` looks back |
| `without_worker` | `60` | A job has been waiting for this many seconds and no worker runs its queue |
| `stalled_worker` | `true` | A worker runs one job for longer than the lease of the connection |

You also get an alert when a queue connection cannot be read at all.

### Rules for One Queue
Some queues are allowed to be slow. Give such a queue its own rules under `alerts.queues`. The rules you leave out keep their normal value:
```php
'queues' => [
    'reports' => ['wait_time' => 3600],
],
```

### Listening for Alerts
Cynosure emits a [signal](/versions/4.x/signals) for every alert, so your application can react to it in its own way:
```php
use Doppar\Cynosure\Signals\AlertRaised;
use Phaseolies\Support\Facades\Log;
use Phaseolies\Support\Facades\Signal;

Signal::on(AlertRaised::class, function (AlertRaised $signal) {
    Log::critical($signal->problem->message);
});
```

These signals are available in the `Doppar\Cynosure\Signals` namespace:

| Signal | Emitted when | Properties |
| --- | --- | --- |
| `AlertRaised` | A problem starts, or a reminder is due | `problem`, `reminder` |
| `AlertResolved` | A problem is solved | `problem` |
| `QueueActionPerformed` | Someone uses a button on the dashboard | `action`, `connection`, `queue`, `failedId`, `affected`, `userId` |

A `problem` has a `rule`, a `connection`, a `queue` and a `message`. Every action on the dashboard is also written to your application log with the id of the user.

## Cleaning Up
Old records are not needed forever. Add the `cynosure:prune` command to your schedule to delete them every day:
```php
$schedule->command('cynosure:prune')->daily();
```

The `retention` part of the config file says how many hours each kind of record is kept:

| Setting | Default | Records |
| --- | --- | --- |
| `finished` | `24` | Finished jobs in the job history |
| `failed` | `168` (7 days) | Failed jobs in the job history |
| `minutes` | `48` | Numbers per minute, for the ranges up to 24 hours |
| `hours` | `2160` (90 days) | Numbers per hour, for the ranges of 7 and 30 days |
| `backlog` | `720` (30 days) | Numbers of waiting jobs |
| `alerts` | `720` (30 days) | Solved alerts |

This does not delete the failed jobs of the queue itself. They stay until you retry or delete them.

## Configuration
These settings are at the top level of `runtime/config/cynosure.php`:

| Setting | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Turns the dashboard and the counting on or off. Also `CYNOSURE_ENABLED` in `env.toml` |
| `path` | `cynosure` | The address of the dashboard. Also `CYNOSURE_PATH` |
| `middleware` | `[]` | Middleware for all dashboard pages |
| `abilities` | see [Access](#access) | The names of the two Guard abilities |
| `connections` | `null` | The queue connections to show |
| `database` | `null` | The database connection for the tables of Cynosure. Also `CYNOSURE_DATABASE` |

If you [cache your routes](/versions/4.x/routing), run `php pool route:cache` again after you change the path or the middleware.

### More Than One Queue Connection
Cynosure shows the default connection of your queue. When you use more than one, name them all:
```php
'connections' => ['database', 'redis'],
```

### A Separate Database
Set `CYNOSURE_DATABASE` to the name of a connection in `runtime/config/database.php` to keep the numbers out of your main database. Set it before you run the migrations, so that the tables are created there.
