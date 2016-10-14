## Top-Level Architecture

### wire.app.repository

1. wire.app.repository.announce
1. wire.app.repository.audio
1. wire.app.repository.cache
1. wire.app.repository.call_center
1. wire.app.repository.client
1. wire.app.repository.connect
1. wire.app.repository.conversation
1. wire.app.repository.cryptography
1. wire.app.repository.event
1. wire.app.repository.event_tracker
1. wire.app.repository.giphy
1. wire.app.repository.links
1. wire.app.repository.search
1. wire.app.repository.storage
1. wire.app.repository.system_notification
1. wire.app.repository.user

### wire.app.service

1. wire.app.service.announce
1. wire.app.service.asset
1. wire.app.service.call
1. wire.app.service.client
1. wire.app.service.connect
1. wire.app.service.connect_google
1. wire.app.service.conversation
1. wire.app.service.cryptography
1. wire.app.service.giphy
1. wire.app.service.notification
1. wire.app.service.search
1. wire.app.service.storage
1. wire.app.service.user
1. wire.app.service.web_socket

### wire.app.util

1. wire.app.util.debug

### wire.app.view

1. wire.app.view.actions
1. wire.app.view.archive
1. wire.app.view.background
1. wire.app.view.content
1. wire.app.view.conversation_list
1. wire.app.view.debug_view
1. wire.app.view.loading
1. wire.app.view.main
1. wire.app.view.modals
1. wire.app.view.settings
1. wire.app.view.start_ui
1. wire.app.view.title
1. wire.app.view.warnings
1. wire.app.view.welcome

## Content Security Policy (CSP)

**Read more:** https://developer.mozilla.org/en-US/docs/Web/Security/CSP/CSP_policy_directives

CSP header values are defined in https://github.com/wireapp/wire-webapp/blob/dev/aws/main.py

## Main Entry Points

### From backend to database

**z.conversation.ConversationRepository.on_conversation_event**
- Receives new incoming events

**z.cryptography.CryptographyMapper.map_generic_message**
- Converts **Generic message** into **Database Record**

### From database to view

**z.conversation.EventMapper.map_json_event**
- Converts **Database Record** into **Entity**