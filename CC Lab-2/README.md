# LAB-2 CLOUD COMPUTING
## PES2UG24CS823
### SHARATH GOWDA GR

## Overview
This project is a FastAPI-based monolithic application demonstrating event registration, viewing registered events, and checkout.

## Optimized Routes (Code Reference)
The following optimized route handlers were implemented:

```python
# ------------------ OPTIMIZED EVENTS ROUTE ------------------
@app.get("/events", response_class=HTMLResponse)
def events(request: Request, user: str):
    db = get_db()
    rows = db.execute("SELECT * FROM events").fetchall()

    return templates.TemplateResponse(
        "events.html",
        {"request": request, "events": rows, "user": user}
    )


@app.get("/register_event/{event_id}")
def register_event(event_id: int, user: str):
    if event_id == 404:
        1 / 0  # intentional crash for monolithic demo

    db = get_db()
    db.execute("INSERT INTO registrations VALUES (?,?)", (user, event_id))
    db.commit()

    return RedirectResponse(f"/my-events?user={user}", status_code=302)


# ------------------ OPTIMIZED MY-EVENTS ROUTE ------------------
@app.get("/my-events", response_class=HTMLResponse)
def my_events(request: Request, user: str):
    db = get_db()
    rows = db.execute(
        """
        SELECT events.name, events.fee
        FROM events
        JOIN registrations ON events.id = registrations.event_id
        WHERE registrations.username=?
        """,
        (user,)
    ).fetchall()

    return templates.TemplateResponse(
        "my_events.html",
        {"request": request, "events": rows, "user": user}
    )


@app.get("/checkout", response_class=HTMLResponse)
def checkout(request: Request):
    total = checkout_logic()
    return templates.TemplateResponse(
        "checkout.html",
        {"request": request, "total": total, "user": ""}
    )
```
