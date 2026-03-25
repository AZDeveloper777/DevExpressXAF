# Post-Scaffolding Steps for EF Core with XAF

1. Add `[DefaultClassOptions]` to each business class that should appear in XAF navigation. Without it, the entity usually won't show up in the UI.

2. Register the correct EF Core `DbContext` in startup, not a placeholder or empty scaffolded context. XAF only exposes the model from the `DbContext` actually wired into `.WithDbContext<T>()`.

3. Use `UseChangeTrackingProxies()` for the XAF EF Core setup. This matches the DevExpress-recommended pattern for XAF change tracking.

4. Make all persistent properties `virtual`, not just navigation properties. That includes `string`, `int`, `bool`, `DateTime`, `DateTime?`, `DateTimeOffset`, and nullable FK properties like `int?`.

5. Keep navigation properties `virtual` and collection properties initialized with `ObservableCollection<T>`. This is part of the proxy and change-notification pattern XAF expects.

6. Configure the model to use `ChangeTrackingStrategy.ChangingAndChangedNotificationsWithOriginalValues`. Without original values, saves can fail with errors like the one seen for `JobType.JobTypeName`.

7. Scaffolded EF Core views marked `[Keyless]` are not acceptable as XAF business classes. Each XAF business class needs a real `[Key]` property, and that key should be non-nullable.

8. Adding `using DevExpress.Persistent.Base;` can make `[Index]` ambiguous. In those files, use `[Microsoft.EntityFrameworkCore.Index(...)]` explicitly.

9. PostgreSQL `timestamp with time zone` requires UTC `DateTime` values. If the app writes local times, add EF Core value converters or another normalization step so `DateTime` values are stored as UTC.

10. Scaffolding gets the database shape, but not the XAF requirements. A manual post-scaffold pass is required to make the entities XAF-ready.

## Addendum

1. In the database-first XAF example, `OnModelCreating` also sets `modelBuilder.UsePropertyAccessMode(PropertyAccessMode.PreferFieldDuringConstruction);`. That is part of the official integration pattern and is easy to miss when merging scaffolded code.

2. Keep only one final XAF EF Core `DbContext` and make sure `[TypesInfoInitializer(typeof(DbContextTypesInfoInitializer<...>))]` is applied to that retained context. The DevExpress database-first guidance explicitly removes the old template context after the scaffolded one is integrated.

3. XAF EF Core does not support composite keys, keyless entity types, or owned entity types as business classes. If the database contains those shapes, create XAF-facing classes with a single supported key instead.

4. If the same `DbContext` is created outside XAF, change-tracking proxies still need to be enabled there too. Otherwise you can get different behavior between XAF and non-XAF code paths.

5. `options.PreFetchReferenceProperties()` is part of the recommended EF Core object space provider setup. It helps reference properties load correctly in XAF UI scenarios.

6. The XAF-valid EF Core startup examples also include `UseObjectSpaceLinkProxies()` alongside `UseChangeTrackingProxies()`. That should be verified against the app's startup configuration.

7. If a reference property uses `ExpandObjectMembers` or a Detail Property Editor, initialize that referenced object when the parent object is created. DevExpress documents doing this through `IXafEntityObject`, `IObjectSpaceLink`, and `OnCreated()`.
