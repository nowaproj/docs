---
title: Use Cloud Firestore
description: Create your Firestore database, add collections and queries in the Data panel, test queries against your data and show the results in your app.
sidebar_label: Cloud Firestore
keywords: [Firestore, Cloud Firestore, Firebase database, create database, test mode, production mode, security rules, collections, sub collections, documents, queries, query builder, where, orderBy, snapshots, stream, count, Data Builder, NoSQL, Data panel, Firestore tab, New collection, New query, sub-collection, FirestoreService, collections.dart, queries.dart]
---

Cloud Firestore is Firebase's database. It's where your app keeps things like orders, messages or user profiles, so everyone who uses your app sees the same, up-to-date data. In Nowa you describe what your data looks like, build queries that fetch it, test them against your real database and show the results on your screens.

Firestore keeps data as **documents** grouped into **collections**. A shop app might have a `products` collection with one document per product, each with fields such as `name` and `price`. A **query** asks for some of those documents, such as "products under 50, cheapest first".

## Before you start

- A project connected to Firebase. See [Connect Firebase](connect.md).
- A Cloud Firestore database in your Firebase project. Nowa doesn't create it, but it's quick: see [Create your Firestore database](#create-your-firestore-database).
- If you use the Windows desktop app, you can't test queries inside Nowa. See [Firebase on Windows](../../troubleshooting/known-issues.md#firebase-on-windows).

## Create your Firestore database

You create the database once, in the Firebase console.

1. Open your project in the [Firebase console](https://console.firebase.google.com/).
2. In the left panel, go to **Databases & Storage** → **Firestore**.
3. Click **Create database**.
4. Pick a location for your database. If you can't choose one, your project already has a location set.
5. Choose how your database starts:
   - **Test mode** lets anyone read and change your data. It's handy while you build and try things out, but review your rules before you launch.
   - **Production mode** blocks every read and write from your app until you add rules that allow them.
6. Click **Create**.

Rules (Firestore Security Rules) decide who can read and change your data. You edit them in the console under **Databases & Storage** → **Firestore** → **Rules**. Before you share your app, change them so that people can only reach the data they should, for example so each signed-in user can only see their own orders. Firebase's [Get started with Security Rules](https://firebase.google.com/docs/firestore/security/get-started) has ready-made examples, and its [quickstart](https://firebase.google.com/docs/firestore/quickstart#create) has these setup steps.

## Add collections and queries {#add-collections-and-queries}

Your collections and queries live in the **Firestore** tab of the **Data** panel, the database icon in the left sidebar.

1. Open the **Data** panel and click the **Firestore** tab. It lists your **Collections** and **Queries**, with a search field on top.
2. Click **+** (**Add**) and choose **New collection** or **New query**. In a project that has none yet, you can also click **Add collection**.
3. Type a name, such as `orders` or `pendingOrders`, and click **Add** (for a collection) or **Create** (for a query).
4. Click a collection or a query in the list to open it in its editor, described below.

{/* CAPTURE: id=integrations-firebase-firestore-3 what=the Data panel on the Firestore tab (Data icon in the sidebar highlighted) with the search field, a collection under Collections and a query under Queries, and the + (Add) menu open with New collection and New query needs=Firebase project */}

To put a collection inside another one, such as each order's `items`, hover the parent and click its **+** (**Add sub-collection**). To delete a collection or query, right-click it and choose **Remove**. If the tab says "Firebase isn't connected", click **Open Firebase settings** and [connect Firebase](connect.md) first. If it says "Couldn't load Firestore", click the same button, then **Refresh/Update apps and config files**.

## Define your collections

A collection is a list of documents, such as `orders`. In Nowa, each collection is a [data model](../../logic/models.md): a description of the fields one document has, such as an order's customer name and total. Your queries use it to turn documents into data your screens can show. It describes the structure only. A collection appears in Firestore when you add its first document.

Click a collection in the **Firestore** tab to open the **Collections** editor. It shows the collection's field list, with a details panel on the right:

1. Click **+ Field**. A new field named `var1` appears as text (**String**), with its name selected. Type the field's name.
2. Click the field's type to pick another one, such as whole number (**int**), decimal number (**double**) or yes/no (**bool**).
3. Click a field to edit it on the right. The panel, headed **Edit** and the field's name, has **Name**, **Type**, **Default Value**, **Is Final**, **Is Static** and **Remove**.

{/* CAPTURE: id=integrations-firebase-firestore-2 what=the Collections editor for a collection such as orders with three or four fields of different types, one field selected with its Edit panel on the right (Name, Type, Default Value, Is Final, Is Static, Remove), and the Firestore tab of the Data panel on the left needs=Firebase project */}

Double-click a field name to rename it later. The name you give a collection is its name in Firestore, so it must match your database, and field names must match the fields in your documents the same way. Collection names must be unique.

## Build a query

Each query is a function of `FirestoreService`, the list of your queries that Nowa keeps for you. Click a query in the **Firestore** tab to open the **Queries** editor, where you build it one step at a time, a bit like a sentence: "from orders, where status is pending, sorted by date, keep listening".

1. Under **Query**, the builder starts with `FirebaseFirestore.instance`, which stands for your database.
2. Open **Select Collection** and pick a collection. It reads "No Collections" until you define one.
3. Open the dropdown that appears and pick the next step. Fill in its arguments: **Select Field**, **Select Operator** and **Select Value**.
4. Keep adding steps until the query ends in a step that reads or writes data. Click the backspace icon at the top right of the builder to remove the last step.
5. Check the icon at the lower right of the builder. A check mark (tooltip: "Query is Future or Stream, you can run it") means you can test the query. A warning icon (tooltip: "Query not Future or Stream, so you can't run it") means it isn't ready yet.

| Step | What it does | What can follow |
|---|---|---|
| `where` | Keeps documents that match a field, an operator (`>`, `<`, `==`, `!=`, `<=`, `>=` or `contains`) and a value, such as status `==` pending. | `get`, `where`, `orderBy`, `count`, `snapshots` |
| `orderBy` | Sorts by a field, ascending or descending. | `get`, `where`, `orderBy`, `count`, `snapshots` |
| `count` | Counts the documents. | `get` |
| `get` | Reads the documents once. The result arrives a moment later (a Future). | Nothing |
| `snapshots` | Reads and keeps listening, so the result updates live when the data changes (a Stream). | Nothing |
| `doc` | Points at one document. Type its ID or use a parameter. | `set`, `get`, `delete`, `snapshots`, or a sub collection |
| `add` | Adds a new document. | Nothing |
| `set` | Creates or replaces the document at that ID. | Nothing |
| `delete` | Deletes the document. | Nothing |

After the collection you can pick `add`, `doc`, `get`, `where`, `orderBy`, `count` or `snapshots`.

To make a query reusable, open a value dropdown and choose **Create New Param**. A parameter is an input you fill in each time you use the query, such as the lowest price to show. It appears in the **Params** list on the right. Nowa names it `addedParam` and gives it the field's type. Double-click it in **Params** to rename it. **Enter Value** types a fixed value instead.

The builder has no `update` or `limit` step.

## Test a query

The **Test** section sits below the builder in the **Queries** editor. It runs your query against your real database, so you can check the results before you build a screen around them.

1. In **Test**, set a value for each parameter under **Parameters**. Each one is labeled from its name, such as **Min Price** for `minPrice`. Parameters you leave alone use their defaults. For a `double` parameter, type a value with a fraction, such as `50.5`: a whole number such as `50` is dropped and the test runs with the default.
2. Click **Run Test**. The documents it finds show up under **Preview**.
3. For a stream, the button becomes **Restart** and the preview updates as the data changes.

Your Firestore security rules apply to the test, the same way they do in your app. With rules that don't allow the read, such as the locked rules of a database created in production mode, the preview shows "No Data was found." with an **Error:** line such as `[cloud_firestore/permission-denied] Missing or insufficient permissions.`

{/* CAPTURE: id=integrations-firebase-firestore-1 what=the Queries editor for a query such as productsByPrice (collection products, where price >= minPrice, orderBy price descending, snapshots) with the check mark at the lower right, the Test section with Min Price set to a value with a fraction, Restart and a Preview of two documents as JSON, the Params list on the right, and the Firestore tab of the Data panel on the left needs=Firebase project with a Firestore database and a few documents */}

The preview shows your documents as JSON (a plain-text list of fields and values), "Data was added successfully" after an `add`, or "No Data was found." for an empty result. If the query fails, an **Error:** line with the message appears under "No Data was found."

:::warning
Test runs against your real database. `add`, `set` and `delete` change real data, so test them on a throwaway project.
:::

On the Windows desktop app, a message covers the **Test** section: "Testing Firestore Queries isn't possible on Windows version". See [Firebase on Windows](../../troubleshooting/known-issues.md#firebase-on-windows) for ways around it.

## Use a query in your app

**Show the results.** Wrap the widget that should show them, such as a **List View**, in a [Data Builder](../show-data.md). It loads the data and hands it to the widgets inside.

1. Select the widget, click **Add Wrapper** and choose **Data Builder**.
2. In **Details**, set **Source** to **Firestore**.
3. Next to **Query**, click the button and pick your query in **Select Firestore Query**. Fill in its parameters below, if it has any.
4. Inside the Data Builder, `data` holds the result. For a list, `data.docs` has one entry per document, and each entry's `data()` holds your fields, such as `name` and `price`. To fill a **List View**, follow [Show a list](../show-data.md#show-a-list) and connect **List** to `data.docs`.

On the board, Nowa doesn't call Firestore. A list shows three placeholder documents built from your collection's fields, and text reads like `[title]`, so you can design the layout before real data arrives. Click **Play** on the screen, or run the app, to see your real documents. In the Windows desktop app, click **Run** instead: the **Embedded preview** runs the web version of your app. Or run it on an Android emulator or a phone.

**Run it from an event.** To save an order when someone taps **Place order**, for example, use Circuit. [Add a node](../../logic/circuit.md#add-a-node) from the **FIREBASE** category and pick your query. Set its parameters. A query that ends in `get`, `add`, `set` or `delete` returns a Future, so use **Future Options** for what happens next. For `add` and `set`, pass a model object: the document's fields, filled in.

:::tip
Prefer to describe it? Ask Nowa AI in **Agent** mode, for example: "Show the documents from my orders query in a list on the Orders screen." Check it with **Play**.
:::

## Next steps

- [Show data in your UI](../show-data.md)
- [Sign users in with Firebase](auth.md)
- [Send push notifications](notifications.md)
