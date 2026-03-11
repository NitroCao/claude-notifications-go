# DingTalk/钉钉 Webhook Integration

Send Claude Code notifications to DingTalk (钉钉) with Markdown-formatted messages via a custom robot.

## Overview

DingTalk integration uses custom robot webhooks to post Markdown messages to group chats. Three security modes are supported by DingTalk; this integration handles the **signing (加签)** mode natively via automatic HMAC-SHA256 URL signing.

## Setup

### 1. Create a Custom Robot

1. Open DingTalk and go to your target group chat
2. Click **Group Settings** (gear icon) → **Intelligent Group Assistant** → **Add Robot**
3. Select **Custom Robot** (自定义机器人)
4. Give your robot a name (e.g., "Claude Notifications")
5. Choose a security method (see below)
6. Agree to terms and click **Finish**

### 2. Choose a Security Method

DingTalk requires one of three security methods:

| Method | Description | Configuration |
|--------|-------------|---------------|
| **Custom Keyword** | Messages must contain a specified keyword | No extra config needed |
| **IP Allowlist** | Restrict to specific IP addresses | No extra config needed |
| **Signing (加签)** | HMAC-SHA256 signature per request | Set `secret` in config |

For the **Signing** mode, copy the **Secret** shown in the robot setup dialog — you'll need it for configuration.

### 3. Copy Webhook URL

Your webhook URL will look like:
```
https://oapi.dingtalk.com/robot/send?access_token=YOUR_ACCESS_TOKEN
```

## Configuration

### Without signing (Keyword or IP allowlist mode)

```json
{
  "notifications": {
    "webhook": {
      "enabled": true,
      "preset": "dingtalk",
      "url": "https://oapi.dingtalk.com/robot/send?access_token=YOUR_ACCESS_TOKEN"
    }
  }
}
```

### With signing (加签 mode)

```json
{
  "notifications": {
    "webhook": {
      "enabled": true,
      "preset": "dingtalk",
      "url": "https://oapi.dingtalk.com/robot/send?access_token=YOUR_ACCESS_TOKEN",
      "secret": "SECxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    }
  }
}
```

When `secret` is set, each request automatically appends `timestamp` and `sign` query parameters computed via HMAC-SHA256.

## Message Format

Messages are sent as DingTalk Markdown:

```json
{
  "msgtype": "markdown",
  "markdown": {
    "title": "Task Complete",
    "text": "### ✅ Task Complete\n\nYour task has been completed.\n\n> Session: abc-123"
  },
  "at": {
    "isAtAll": false
  }
}
```

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `sign not match` | Wrong secret or clock skew | Verify the secret and ensure system time is accurate |
| `keyword not in content` | Keyword security mode | Add the required keyword to message content |
| `invalid access_token` | Wrong or expired token | Re-copy the webhook URL from DingTalk |
| `HTTP 400` | Malformed request | Check that the URL includes a valid `access_token` |
