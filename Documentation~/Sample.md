# Samples

## Step 1: Import samples in project
To get these samples, Push the `Import into Project` button on Package Manager.

| ![img.png](Images/import_sample.png) |
|--------------------------------------|

## Step 2: Open sample scene
Open `SimpleChatSample.unity` scene.

| ![img.png](Images/open_sample_scene.png) |
|------------------------------------------|

## Step 3: Allow the sample to connect
For security, new Sendbird applications turn off two things by default: logging in without an access token, and retrieving the user list. This sample needs both, so turn them on only in a **test application**. If you enter an access token when you sign in, you don't need the first one.

In the [Sendbird Dashboard](https://dashboard.sendbird.com), select your application, go to **Settings > Application > Security**, and change:

1. **Access token permission**: select **Read & Write**, so the sample can log in with only a user ID.
2. **Access control list**: turn on **Allow retrieving user list**, so the sample can show users to invite.

Select **Save** in each section.

Or use the [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later, which requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x). In `sendbird setup`, select your **test application** and save it as the default, because the next commands change that application.

```bash
npm install -g @sendbird/cli@latest
sendbird setup
sendbird app auth-policy set --guest-user-policy 0 --yes
sendbird app sdk-acl set --allow-user-list-from-sdk true --yes
```

To turn them off again, run the last two commands with `--guest-user-policy 2` and `--allow-user-list-from-sdk false`.

A user who has been issued a token always needs it, so to log in without a token, use a user ID that has none.

> **Warning**: With these settings, anyone who has your application ID can log in as any user who has no token, and can list your users. Don't use them in production. Select **Deny login**, turn off **Allow retrieving user list**, and authenticate users with a token.
