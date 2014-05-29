### Mindapp View
mindapp view is already wrapped inside the `form_for ... end` to control the flow according to the mind map in Freemind, so if you want to use the form, just use the text_field_tag, select_tag right away.
(see examples in `views/users/pwd/enter.html.erb` or `views/users/user/enter_user.html.erb`)

### Rails View
for Rails view, such in haml or any other view, the form works normally, if you want to create a form in those view then you need to use `form_for ... end` normally.


