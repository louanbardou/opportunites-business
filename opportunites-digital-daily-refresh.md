---
id: opportunites-digital-daily-refresh
enabled: true
owner: space:opportunites-business-appels-d-offres-digital
execution:
  kind: space_action
  slug: opportunites-business-appels-d-offres-digital
  action: refreshOpportunities
  args: {}
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 08:12:23
metadata:
  tags: [cron:timing-window-start:07:45:00, cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"0a31679a-a63d-4e2f-9dcf-47c13726fddb","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"3f497e5c-6cab-4775-abd7-26bbc456667e"}'
  presentation_locale: en-US
---
Invoke the web artifact's published scheduled action and retain its run history.
