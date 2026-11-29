# Cron Jobs in NestJS – Complete Guide

## 1. What is a Cron Job?

A Cron Job is a task that executes automatically at a scheduled time or at a recurring interval.

Instead of manually triggering a task, we define when it should execute.

### Real-world examples

- Delete expired sessions every 5 minutes.
- Send a reminder email every day at 9 AM.
- Generate a report every Sunday.
- Back up the database every day at midnight.
- Fetch external API data every 30 minutes.
- Send pending notifications at a specific time.

### Without a Cron Job

Someone needs to manually trigger the task.

### With a Cron Job

The system automatically executes the task according to the schedule we define.

---

## 2. How Cron Jobs Work

Suppose we want to delete expired sessions from our database every 5 minutes.

```text
NestJS Application
       |
       |
   Cron Scheduler
       |
       | Every 5 minutes
       |
   Session Service
       |
       |
   PostgreSQL Database
       |
       |
 Delete Expired Sessions
```

The scheduler automatically calls the service method at the scheduled time.

---

## 3. Implement Cron Jobs in NestJS

### Step 1: Install the package

```bash
npm install @nestjs/schedule
```

Using PNPM:

```bash
pnpm add @nestjs/schedule
```

---

### Step 2: Register ScheduleModule

In your `app.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { ScheduleModule } from '@nestjs/schedule';

@Module({
  imports: [
    ScheduleModule.forRoot(),
  ],
})
export class AppModule {}
```

> Important: Register `ScheduleModule.forRoot()` only once in the application.

---

### Step 3: Create a service

```bash
nest g service tasks
```

This creates the TasksService.

---

### Step 4: Implement the Cron Job

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';

@Injectable()
export class TasksService {

  private readonly logger = new Logger(TasksService.name);

  @Cron(CronExpression.EVERY_5_MINUTES)
  handleCron() {
    this.logger.log('Cron job executed every 5 minutes');
  }

}
```

Now the method automatically executes every 5 minutes.

---

## 4. Understanding Cron Expressions

Cron expressions define when a scheduled task should execute.

The standard 5-field format is:

```text
MINUTE HOUR DAY MONTH WEEKDAY
```

Example:

```text
*/5 * * * *
```

| Field | Meaning | Allowed Values |
|---|---|---|
| Minute | Minute of the hour | 0–59 |
| Hour | Hour of the day | 0–23 |
| Day | Day of the month | 1–31 |
| Month | Month | 1–12 |
| Weekday | Day of the week | 0–7 |

In NestJS, the cron package also supports an optional sixth field for seconds.

```text
SECOND MINUTE HOUR DAY MONTH WEEKDAY
```

---

## 5. Common Cron Expressions

| Cron Expression | Execution |
|---|---|
| `* * * * *` | Every minute |
| `*/2 * * * *` | Every 2 minutes |
| `*/5 * * * *` | Every 5 minutes |
| `*/10 * * * *` | Every 10 minutes |
| `*/15 * * * *` | Every 15 minutes |
| `*/30 * * * *` | Every 30 minutes |
| `0 * * * *` | Every hour |
| `0 */2 * * *` | Every 2 hours |
| `0 0 * * *` | Every day at midnight |
| `0 3 * * *` | Every day at 3 AM |
| `0 15 * * *` | Every day at 3 PM |
| `30 15 * * *` | Every day at 3:30 PM |
| `0 9 * * *` | Every day at 9 AM |
| `0 9 * * 1` | Every Monday at 9 AM |
| `0 9 * * 1-5` | Monday to Friday at 9 AM |
| `0 12 * * 0` | Every Sunday at noon |
| `0 0 1 * *` | First day of every month at midnight |

---

## 6. Understanding `*/5`

```cron
*/5 * * * *
```

The `*/5` means every 5 minutes.

It is equivalent to:

```text
Minute: Every 5 minutes
Hour: Every hour
Day: Every day
Month: Every month
Weekday: Every day of the week
```

Execution example:

```text
10:00
10:05
10:10
10:15
10:20
10:25
```

---

## 7. Run a Job at 3 PM

```typescript
@Cron('0 15 * * *')
handleCron() {
  console.log('Executed at 3 PM');
}
```

Explanation:

```text
0  = Minute
15 = Hour
*  = Any day
*  = Any month
*  = Any weekday
```

This executes every day at 3 PM.

---

## 8. Using CronExpression Constants

Instead of writing cron expressions manually, NestJS provides predefined constants.

```typescript
import { Cron, CronExpression } from '@nestjs/schedule';

@Cron(CronExpression.EVERY_5_MINUTES)
handleCron() {
  console.log('Executed every 5 minutes');
}
```

### Common constants

| Constant | Meaning |
|---|---|
| `EVERY_MINUTE` | Every minute |
| `EVERY_5_MINUTES` | Every 5 minutes |
| `EVERY_10_MINUTES` | Every 10 minutes |
| `EVERY_30_MINUTES` | Every 30 minutes |
| `EVERY_HOUR` | Every hour |
| `EVERY_DAY_AT_MIDNIGHT` | Every day at midnight |
| `EVERY_DAY_AT_NOON` | Every day at noon |
| `EVERY_DAY_AT_1AM` | Every day at 1 AM |

You can use constants or custom cron expressions.

---

## 9. Real-world Example: Delete Expired Sessions

Suppose we have a sessions table:

```sql
CREATE TABLE sessions (
    id SERIAL PRIMARY KEY,
    user_id INTEGER,
    expires_at TIMESTAMP
);
```

We want to automatically delete sessions that have expired.

### Step 1: Create the service

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Session } from './session.entity';

@Injectable()
export class TasksService {

  private readonly logger = new Logger(TasksService.name);

  constructor(
    @InjectRepository(Session)
    private readonly sessionRepository: Repository<Session>,
  ) {}

  @Cron(CronExpression.EVERY_5_MINUTES)
  async deleteExpiredSessions() {

    this.logger.log('Deleting expired sessions');

    const result = await this.sessionRepository
      .createQueryBuilder()
      .delete()
      .where('expires_at < NOW()')
      .execute();

    this.logger.log(
      `Deleted ${result.affected ?? 0} expired sessions`,
    );
  }
}
```

### What happens?

1. NestJS starts.
2. The scheduler registers the cron job.
3. Every 5 minutes, `deleteExpiredSessions()` executes.
4. The method executes a DELETE query.
5. Expired sessions are deleted.

---

## 10. Real-world Example: Send Daily Email

Suppose you want to send a daily report email at 9 AM.

```typescript
import { Injectable } from '@nestjs/common';
import { Cron } from '@nestjs/schedule';

@Injectable()
export class ReportService {

  @Cron('0 9 * * *')
  async sendDailyReport() {

    console.log('Generating daily report');

    // Fetch report data
    // Generate report
    // Send email

  }
}
```

This executes every day at 9 AM according to the configured timezone.

---

## 11. Configure Timezone

Suppose your application server runs in UTC, but you want the job to run at 9 AM Indian Standard Time.

```typescript
@Cron('0 9 * * *', {
  timeZone: 'Asia/Kolkata',
})
sendDailyReport() {
  console.log('Report executed at 9 AM IST');
}
```

This ensures the schedule is interpreted in the specified timezone.

Common timezones:

| Timezone | Meaning |
|---|---|
| `Asia/Kolkata` | India |
| `Europe/London` | London |
| `America/New_York` | New York |
| `Asia/Tokyo` | Tokyo |
| `UTC` | UTC timezone |

---

## 12. Prevent Overlapping Executions

Suppose a job runs every 5 minutes.

But the job takes 8 minutes to complete.

Without overlap protection:

```text
10:00 - Job 1 starts
10:05 - Job 2 starts
10:08 - Job 1 finishes
10:10 - Job 3 starts
```

Multiple instances of the same job may execute simultaneously.

You can use `waitForCompletion`.

```typescript
@Cron('*/5 * * * *', {
  waitForCompletion: true,
})
async handleCron() {

  console.log('Job started');

  await this.performTask();

  console.log('Job completed');
}
```

When `waitForCompletion` is enabled, the next scheduled invocation is skipped while the current invocation is still running.

> It prevents overlapping executions within the scheduler instance. It is not a distributed lock across multiple servers.

---

## 13. Cron Jobs in a Multiple-instance Application

Suppose you deploy your NestJS application using Docker:

```text
                 Load Balancer
                      |
          ------------------------
          |          |           |
      Container 1  Container 2  Container 3
          |          |           |
          Cron       Cron        Cron
          |          |           |
          ------------------------
                  Database
```

If all three containers run the same cron job:

```typescript
@Cron('*/5 * * * *')
```

The job can execute three times every 5 minutes.

### Problem

If you are sending emails:

- Container 1 sends email.
- Container 2 sends the same email.
- Container 3 sends the same email.

The user may receive duplicate emails.

### Solutions

- Distributed locks.
- Database locks.
- Redis locks.
- Dedicated scheduler service.
- Job queue such as BullMQ.
- Cloud-based scheduling services.

`waitForCompletion` alone does not solve the multiple-container problem.

---

## 14. Cron Job vs Queue

| Cron Job | Queue |
|---|---|
| Executes based on a schedule | Executes when a job is added |
| Good for recurring tasks | Good for background processing |
| Can directly execute a method | Workers process queued jobs |
| Can run tasks periodically | Supports retries and job management |
| Scheduling is its primary purpose | Processing and distributing workloads are its primary purpose |

### Example Cron Job

```text
Every day at 9 AM
       |
       |
Generate Report
```

### Example Queue

```text
API Request
    |
    |
Add Job to Queue
    |
    |
Redis
    |
    |
Worker
    |
    |
Send Email
```

### Cron + Queue

In production, both can be used together:

```text
Cron Job
   |
   | Every day at 9 AM
   |
Fetch Users
   |
   |
Add Email Jobs to Queue
   |
   |
Redis / BullMQ
   |
   |
Workers
   |
   |
Send Emails
```

This is useful when you have a large number of emails or background tasks.

---

## 15. Cron Job vs Interval vs Timeout

NestJS provides three common scheduling mechanisms.

### Cron

Runs according to a cron schedule.

```typescript
@Cron('*/5 * * * *')
handleCron() {
  console.log('Every 5 minutes');
}
```

### Interval

Runs repeatedly after a fixed interval of milliseconds.

```typescript
import { Interval } from '@nestjs/schedule';

@Interval(5000)
handleInterval() {
  console.log('Every 5 seconds');
}
```

### Timeout

Runs once after the specified number of milliseconds from application startup.

```typescript
import { Timeout } from '@nestjs/schedule';

@Timeout(5000)
handleTimeout() {
  console.log('Runs once after 5 seconds');
}
```

### Comparison

| Feature | Cron | Interval | Timeout |
|---|---|---|---|
| Repeating | Yes | Yes | No |
| Specific time | Yes | No | No |
| Fixed delay | Based on schedule | Yes | Yes, once |
| Example | 9 AM every day | Every 5 seconds | 5 seconds after startup |

---

## 16. Cron Job Logging

Use NestJS Logger instead of only `console.log`.

```typescript
import { Logger } from '@nestjs/common';

private readonly logger = new Logger(TasksService.name);

@Cron('*/5 * * * *')
async handleCron() {

  this.logger.log('Cron job started');

  try {

    // Perform task

    this.logger.log('Cron job completed');

  } catch (error) {

    this.logger.error('Cron job failed', error.stack);

  }
}
```

Logging helps you identify:

- When the job started.
- When the job completed.
- How many records were processed.
- Whether an error occurred.

---

## 17. Important Production Considerations

### 1. Handle errors

Don't allow a failed task to silently go unnoticed.

### 2. Add logging

Record job start, completion and failure.

### 3. Avoid duplicate processing

Use idempotency, database constraints or distributed locking where appropriate.

### 4. Consider execution time

If a task takes longer than its scheduling interval, consider overlapping executions.

### 5. Consider multiple instances

The same cron job may execute on every running application instance.

### 6. Use timezone configuration

Avoid unexpected execution times due to server timezone differences.

### 7. Don't process too much data at once

Use batching for large database operations.

### 8. Monitor the jobs

Monitor failures, execution time and processed records.

---

## 18. Interview Questions

### Q1. What is a Cron Job?

A cron job is a scheduled task that automatically executes at a specified time or recurring interval.

### Q2. How do you implement Cron Jobs in NestJS?

Install `@nestjs/schedule`, register `ScheduleModule.forRoot()` in the root module and use the `@Cron()` decorator on a service method.

### Q3. How do you execute a task every 5 minutes?

```typescript
@Cron('*/5 * * * *')
```

Or:

```typescript
@Cron(CronExpression.EVERY_5_MINUTES)
```

### Q4. How do you execute a task every day at 3 PM?

```typescript
@Cron('0 15 * * *')
```

### Q5. What is the difference between Cron and Interval?

Cron is based on a scheduling expression, while Interval executes repeatedly after a fixed number of milliseconds.

### Q6. What happens if a Cron Job takes longer than its schedule?

The next execution may begin while the previous execution is still running. You can use `waitForCompletion` to skip overlapping invocations within the same scheduler instance, or use appropriate locking mechanisms.

### Q7. What happens if you deploy the application on three servers?

The cron job may execute on all three servers. This can cause duplicate processing.

### Q8. How do you prevent duplicate Cron Job execution?

Use a distributed lock, database locking mechanism, Redis lock or a dedicated scheduler.

### Q9. What is the purpose of `ScheduleModule.forRoot()`?

It initializes the NestJS scheduler and registers scheduled tasks in the application.

### Q10. Can Cron Jobs execute database queries?

Yes. Cron Jobs can call services that interact with databases, APIs, file systems and other services.

### Q11. What is `waitForCompletion`?

It prevents a scheduled invocation from starting while the previous invocation of the same scheduled task is still running. Missed invocations are skipped.

### Q12. What is the difference between Cron and BullMQ?

Cron schedules tasks based on time. BullMQ manages queued background jobs, workers, retries, delays and job processing. They can be combined.

---

## 19. Quick Revision

```typescript
// Every minute
@Cron('* * * * *')

// Every 5 minutes
@Cron('*/5 * * * *')

// Every 10 minutes
@Cron('*/10 * * * *')

// Every hour
@Cron('0 * * * *')

// Every day at midnight
@Cron(CronExpression.EVERY_DAY_AT_MIDNIGHT)

// Every day at 9 AM
@Cron('0 9 * * *')

// Every day at 3 PM
@Cron('0 15 * * *')

// Every Monday at 9 AM
@Cron('0 9 * * 1')

// Every weekday at 9 AM
@Cron('0 9 * * 1-5')
```

---

## 20. Final Summary

Cron Jobs automate tasks that need to run at scheduled times.

In NestJS, we use the `@nestjs/schedule` package.

- `@Cron()` – Schedule tasks using cron expressions.
- `@Interval()` – Execute tasks repeatedly after a fixed interval.
- `@Timeout()` – Execute a task once after a delay.
- `CronExpression` – Provides predefined scheduling expressions.
- `timeZone` – Controls the timezone for the schedule.
- `waitForCompletion` – Skips overlapping invocations within the same scheduler instance.
- Distributed locking – Helps coordinate scheduled work across multiple application instances.

Cron Jobs are commonly used for scheduled reports, email notifications, database cleanup, data synchronization, backups and periodic API calls.
