---
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Let's agree on the design for a small change before I code it: an Export CSV button on our invoices page. The user is one accountant, once a month, in Excel, about 3,000 invoices. The page is:

```python
@app.get("/invoices")
@login_required
def invoices():
    q = Invoice.query.filter_by(org_id=current_user.org_id)
    if request.args.get("status"):
        q = q.filter_by(status=request.args["status"])
    return render_template("invoices.html", page=q.order_by(Invoice.issued_on.desc()).paginate(per_page=50))
```
