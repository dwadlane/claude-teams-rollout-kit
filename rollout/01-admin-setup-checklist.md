# Admin Setup Checklist

Do these in order. Skipping ahead is how rollouts stall in week one.

## Phase 0: Before Touching the Console
- [ ] Find the real Microsoft 365 Global Admin. The person who "set up 365" often isn't one, and the connector stalls without true admin rights.
- [ ] Confirm the seat count and pick wave 1: 3 to 5 curious people, one per role.
- [ ] Choose invite-only provisioning for a first rollout. No surprise seats.

## Phase 1: Claude Org and Domain
- [ ] Create the Claude Team org and buy seats. Agree who owns billing.
- [ ] Verify the company domain.
- [ ] Before turning on domain capture, tell anyone with a personal Claude account on the company email to export their chats. The merge can't be undone.

## Phase 2: Single Sign-On
- [ ] Set up Microsoft Entra ID sign-on.
- [ ] Test with one admin account before anyone else.

## Phase 3: Microsoft 365 Connector
- [ ] Global Admin grants tenant-wide consent to the two Claude apps in Entra.
- [ ] Claude org Owner turns on the Microsoft 365 connector in the admin console. Both steps are needed.
- [ ] Test on one account: can it read SharePoint, OneDrive, Outlook and Teams?
- [ ] Blocked by an access policy message? Check Entra Conditional Access first, not the Claude side.
- [ ] Tell staff on day one: the connector reads, it doesn't write, edit Excel or send.

## Phase 4: Data Settings
- [ ] Confirm the "no training on your data" setting is on, and show staff.
- [ ] Set conversation retention.
- [ ] Turn on only the connectors wave 1 needs. Add the next one once the first is a habit.
- [ ] Add "remove Claude seat" to the staff offboarding checklist.

## Phase 5: Pilot
- [ ] Move to the 60-day playbook. Don't invite everyone until the pilot has a real win.
