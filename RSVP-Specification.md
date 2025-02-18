# RSVP Screen

## Overview
Screen for responding to event invitations

## Screen Specifications

### Components
1. Event Information Section
   - Event title
   - Event date and time

3. RSVP Form Section
   - Accept / Decline selection (required)
   - Restriction field (if selected to ask by host, optional)
   - Your information field (required)
     - name, email
     - if logged in, fill in automatically (allow to change?)
   - Companion information field (optional)
     - name
     - if logged in and family registered, select from family list
     - Add person button
       - add one line input field
   - Message field (optional)
   - Terms of use (checkbox, required)
     - show only when user email is filled
   - Submit button
     - send email to host
     - send email to guest
     - save response to database (name, email, restriction, message, terms of use, companion name[])
     - save user name ? (if updated)
     - save family information to database (name[]) (if updated)
     - transition to RSVP Submitted screen


## Verification Items
### RSVP Form Section
### Event Information Section
- [ ] Correct display of all event details
- [ ] Proper formatting of date and time

### RSVP Form Section
- [ ] Accept / Decline selection functionality
- [ ] Restriction field functionality
- [ ] Your information field functionality
- [ ] Companion information field functionality
- [ ] Message field functionality
- [ ] Terms of use functionality
- [ ] Submit button functionality
- [ ] Form submission confirmation

## API
- Initial display
  - Event information retrieval ( thumbnail, title, start time, end time )
  - User information retrieval ( name, email )
  - Family information retrieval ( name[] )
- Submit button click
  - RSVP information registration ( name, email, restriction, message, terms of use, companion name[] )
  - User name update (if updated)
  - Family information update (if updated)
  - Email sending
