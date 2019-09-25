This page will show how you can setup the middleware to use an inmemory user store. Although you probably will not use this in a production site as you probably wish to keep the user information over application and server reboots it's a nice way to test everything is working.

# Startup.cs
Ok to start using the middleware in the startup.cs file add the following code.
``` csharp
services.AddAuthentication(options =>
            {
                options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
            })
            .AddCookie(options =>
            {
                options.LoginPath = "/SignIn";
                options.LogoutPath = "/SignOut";
                options.ExpireTimeSpan = TimeSpan.FromHours(3);
            })
            .AddSqrl(options =>
            {
                options.CheckMillieSeconds = 60;
                options.CreateUser = SqrlCreateUser;
                options.GetUserVuk = GetUserVuk;
                options.UserExists = UserExists;
                options.UpdateUserId = UpdateUserId;
                options.UnlockUser = UnlockUser;
            })
```
You might have ```services.AuthenticationScheme``` already and maybe the cookies part. The main bit is the AddSqrl method this tells Asp.net to wire up the middleware ready to be used it also sets up the options which we will talk about one by one now.

## The Options
The above code shows how you can setup the options. All but the CheckMillieSeconds and CreateUser options are required.

- CheckMillieSeconds: is used to specify tge number of milliseconds a logib page will wait to poll to see if a login was a success. This will default to 1000 which us a second.
- CreateUser: This is an Action that is passed key information to create an SQRL user. The information it is passed is UserId, Sun, Vuk these value are explained in the terminology page. If you implement this you should store the user to look up later. If you don't implement this the middleware assumes you only want to let exist users only login.