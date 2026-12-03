# VP Lab 13 - Code First MVC "Bookie Nook" (pastel UI + Search)

## Run it (Visual Studio 2022)
1. Open `BookLab.csproj` (File > Open > Project/Solution).
2. Tools > NuGet Package Manager > Package Manager Console, run:
       Add-Migration InitialCreate
       Update-Database
   (creates BooksDb.db with 4 starter books)
3. Press F5. Home page opens; click "All Books" or go to /Books.

If you only have .NET 6 or 7 installed, change `net8.0` in BookLab.csproj to `net6.0`/`net7.0`
and the package versions `8.0.*` to `6.0.*`/`7.0.*`.

## Building it yourself from scratch (what the lab expects)
Step 1  New project > ASP.NET Core Web App (Model-View-Controller), name it BookLab.
Step 2  NuGet: Microsoft.EntityFrameworkCore.Sqlite + Microsoft.EntityFrameworkCore.Tools.
Step 3  Models/Book.cs, Data/AppDbContext.cs  (copy from this project).
Step 4  appsettings.json connection string + Program.cs AddDbContext(UseSqlite).
Step 5  Add-Migration InitialCreate, Update-Database.
Step 6  Controllers/BooksController.cs (copy - includes Search + TempData alerts).
Step 7  Views: _Layout, Books/Index, _BookForm, Create, Edit, Details, Home/Index.
Step 8  wwwroot/css/site.css (pastel theme).
Step 9  F5 and test: search, create (try empty fields), edit, delete.
