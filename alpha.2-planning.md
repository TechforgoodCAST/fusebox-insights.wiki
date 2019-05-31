# alpha.2 planning

## **alpha.2**

- [ ] B security
- [ ] E response form trix
- [ ] E Hide search box
- [ ] E Remove Knowledge Board tab
- [ ] E Rename Assum to Cards in view
- [ ] E Hide focus
- [ ] E redirect back after creating/editing card

### support messages

- [ ] E support_messages to support in url
- [ ] B Should not be able to view support messages if not project member #75
- [ ] E Support messages can be completed #35
- [ ] E Projects are created with a default set of support messages #34
- [ ] E Support message styles & UX
- [ ] E Help texts/eyelet.io

### generic

- [ ] E Update default groups
- [ ] E sort kanban by damage

### styling

- [ ] E Tidy landing page
- [ ] E Tidy footer
- [ ] R Tighten up styles

## **Backlog**

### admin

- plan for pre-alpha update issues on github
- update release notes
- rename repo

### misc

- Guides/docs for using -> framework/standards
- log todos

### enhancements

- E redirect back after editing project
- E insight default to Comment
- E can link to insight
- E edit insight
- E certainty not set?
- E can create private project?
- E Projects have a slug and can be viewed at a path similar to .../<username>/<slug>

### bugs

- B project slug due to acts_as_paranoid
- B group title shown on
- B viewing public project
- B insight id not found on direct visit
- B assumptions sub nav selected on assumptions#show
- B N+1 on assumptions#show
- B visiting a project that doesn't exist
- R event callbacks
- B sticky footer
- EB responsive views

### archive assumption

- ? change flash 'assumption archived' to 'assumption deleted'
- ? admin can un/archive assumptions?

#### refactoring

- R remove haml
- R simplify historic migrations
- R rework focus?
- R project_members -> memberships