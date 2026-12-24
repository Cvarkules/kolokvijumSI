# EventHub — 4. zadatak: Blazor aplikacija

Radiš u projektu `WebApp`. Koristiš postojeće klase `EventService`, `EventRepository` i `Event`.

## 1. Podesi `WebApp/Program.cs` i `_Imports.razor`

Ako je kod tebe `using BusinessLayer;` crveno podvučen, idi na **WebApp → Dependencies → Add Project Reference…** i čekiraj **BusinessLayer**. Proveri da je čekiran i **DataLayer**. Ako je `Event.cs` u posebnom projektu **Entities**, čekiraj i njega.

Na vrhu fajla `WebApp/Program.cs` treba da stoje ove dve linije. Dodaj samo onu koja fali.

```csharp
using BusinessLayer;
using DataLayer;
```

U istom fajlu, odmah iznad `var app = builder.Build();`, treba da stoje ove dve linije. Ako ih već imaš kao na slici, pređi na sledeći korak.

```csharp
builder.Services.AddScoped<EventRepository>();
builder.Services.AddScoped<EventService>();
```

Otvori `WebApp/Components/_Imports.razor` i dodaj na kraj.

```razor
@using BusinessLayer
@using Entities
```

Ako je tvoj `Event.cs` u `DataLayer/Model` i u njemu piše `namespace DataLayer.Model;`, umesto `@using Entities` stavi `@using DataLayer.Model`. Prepiši tačno ime koje kod tebe piše iza `namespace`.

## 2. Obriši probne stranice i nalepi dve nove

U **WebApp/Components/Pages** obriši početne stranice *Home.razor*, *Counter.razor* i *Weather.razor* ako su iz Blazor šablona. *Home.razor* ustupa adresu */* novoj stranici *Events.razor*.

**WebApp/Components/Pages/Events.razor** — napravi Razor komponentu *Events.razor* i zameni ceo njen sadržaj.

```razor
@page "/"
@rendermode InteractiveServer
@inject EventService EventService

<PageTitle>EventHub</PageTitle>

<h1>Događaji</h1>

<a class="btn btn-primary mb-3" href="add">+ Novi događaj</a>

<table class="table table-hover">
    <thead class="table-dark">
        <tr>
            <th>Naziv</th>
            <th>Grad</th>
            <th>Datum</th>
            <th>Mesta</th>
            <th>Cena</th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (Event e in events)
        {
            <tr>
                <td>@e.Name</td>
                <td>@e.City</td>
                <td>@e.EventDate.ToString("dd.MM.yyyy.")</td>
                <td>@e.Capacity</td>
                <td>@(e.Price == 0 ? "besplatno" : $"{e.Price:N2} din")</td>
                <td>
                    <button class="btn btn-sm btn-outline-danger"
                            @onclick="() => Delete(e.IdEvent)">Obriši</button>
                </td>
            </tr>
        }
    </tbody>
</table>

<p class="text-muted">Ukupno događaja: @events.Count</p>

@code {
    private List<Event> events = new();

    protected override void OnInitialized()
    {
        events = EventService.GetAll();
    }

    private void Delete(int idEvent)
    {
        EventService.Delete(idEvent);
        events = EventService.GetAll();
    }
}
```

**WebApp/Components/Pages/AddEvent.razor** — napravi Razor komponentu *AddEvent.razor* i zameni ceo njen sadržaj.

```razor
@page "/add"
@rendermode InteractiveServer
@inject EventService EventService
@inject NavigationManager Navigation

<PageTitle>Novi događaj</PageTitle>

<h1>Novi događaj</h1>

@if (errorMessage != null)
{
    <div class="alert alert-danger">@errorMessage</div>
}

<div style="max-width: 400px">
    <label class="form-label" for="event-name">Naziv</label>
    <input id="event-name" class="form-control mb-2" @bind="form.Name" />

    <label class="form-label" for="event-city">Grad</label>
    <input id="event-city" class="form-control mb-2" @bind="form.City" />

    <label class="form-label" for="event-date">Datum</label>
    <input id="event-date" class="form-control mb-2" type="date" @bind="form.EventDate" />

    <label class="form-label" for="event-capacity">Broj mesta</label>
    <input id="event-capacity" class="form-control mb-2" type="number" @bind="form.Capacity" />

    <label class="form-label" for="event-price">Cena (din)</label>
    <input id="event-price" class="form-control mb-3" type="number" step="0.01" @bind="form.Price" />

    <button class="btn btn-primary" @onclick="Save">Sačuvaj</button>
</div>

@code {
    private Event form = new() { EventDate = DateTime.Today, Capacity = 100 };
    private string? errorMessage;

    private void Save()
    {
        errorMessage = null;

        try
        {
            if (EventService.Add(form))
            {
                Navigation.NavigateTo("/");
            }
            else
            {
                errorMessage = "Događaj nije sačuvan.";
            }
        }
        catch (ArgumentException ex)
        {
            errorMessage = ex.Message;
        }
    }
}
```

## 3. Zameni ceo *WebApp/Components/Layout/NavMenu.razor*

```razor
<div class="top-row ps-3 navbar navbar-dark">
    <div class="container-fluid">
        <a class="navbar-brand" href="">EventHub</a>
    </div>
</div>

<input id="nav-menu-toggle" type="checkbox" title="Otvori meni" class="navbar-toggler" />

<div class="nav-scrollable" onclick="document.getElementById('nav-menu-toggle')?.click()">
    <nav class="flex-column">
        <div class="nav-item px-3">
            <NavLink class="nav-link" href="" Match="NavLinkMatch.All">
                Događaji
            </NavLink>
        </div>

        <div class="nav-item px-3">
            <NavLink class="nav-link" href="add">
                Novi događaj
            </NavLink>
        </div>
    </nav>
</div>
```

## 4. Pokreni aplikaciju

Desni klik na **WebApp → Set as Startup Project**, pa pritisni **F5**. Otvori **Novi događaj**, unesi podatke i klikni **Sačuvaj**. Treba da se vratiš na tabelu sa novim redom. Klikni **Obriši** pored tog reda da proveriš brisanje.
