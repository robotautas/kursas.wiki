# Sukuriame vartotojo profilio puslapį

Sukuriame formą vartotojo redagavimui faile forms.py:

```python
from django import forms
from django.contrib.auth.models import User

class UserChangeForm(forms.ModelForm):
    class Meta:
        model = User
        fields = ['first_name', 'last_name', 'email']
```
Galima būtų jos neaprašinėti ir naudoti defaultinę UserCreationForm, bet tada formoje būtų rodomi tik vartotojo vardo ir slaptažodžio pakeitimo laukai (o mums reikia vardo, pavardės, el. pašto adreso).

Aprašome redagavimo rodinį views.py faile:

```python
from django.views import generic
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib.auth.models import User
from django.urls import reverse_lazy

class ProfileUpdateView(LoginRequiredMixin, generic.UpdateView):
    form_class = UserChangeForm
    template_name = "profile.html"
    success_url = reverse_lazy('profile')

    def get_object(self, queryset=None):
        return self.request.user
```

Pridedame kelią į library/urls.py:

```python
from . import views

    path('profile/', views.ProfileUpdateView.as_view(), name='profile'),
```

Sukuriame profilio redagavimo šabloną profile.html:

```html
{% extends "base.html" %}

{% block "title" %}Profile{% endblock %}

{% block "content" %}
<div class="container mt-5">
    <div class="row justify-content-center">
        <div class="col-md">
            <p><strong>Username: </strong>{{ user.username }}</p>
            <p><strong>First Name: </strong>{{ user.first_name }}</p>
            <p><strong>Last Name: </strong>{{ user.last_name }}</p>
            <p><strong>Email: </strong>{{ user.email }}</p>
            <h2 class="mb-4 text-center">Profile</h2>
            <form method="post">
                {% csrf_token %}
                {% load crispy_forms_tags %}
                {{ form | crispy }}
                <button type="submit" class="btn btn-primary w-100">Update</button>
            </form>
        </div>
    </div>
</div>
{% endblock %}
```

Įdedame naują nuorodą (href="{% url 'profile' %}") į meniu, paveikslėlio ir vartotojo vardo tage, faile base.html:
```html
<li class="nav-item"><a class="nav-link" href="{% url 'profile' %}">
<svg class="bi bi-person" width="1.5em" height="1.5em" viewBox="0 0 16 16" fill="currentColor"
     xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd"
          d="M13 14s1 0 1-1-1-4-6-4-6 3-6 4 1 1 1 1h10zm-9.995-.944v-.002.002zM3.022 13h9.956a.274.274 0 00.014-.002l.008-.002c-.001-.246-.154-.986-.832-1.664C11.516 10.68 10.289 10 8 10c-2.29 0-3.516.68-4.168 1.332-.678.678-.83 1.418-.832 1.664a1.05 1.05 0 00.022.004zm9.974.056v-.002.002zM8 7a2 2 0 100-4 2 2 0 000 4zm3-2a3 3 0 11-6 0 3 3 0 016 0z"
          clip-rule="evenodd"/>
</svg>
{{ user.get_username }}</a></li>
```

# Prie vartotojo pridedame papildomus laukus
Padarysime, kad prie vartotojo leistų prisegti nuotrauką. Ši informacija bus atvaizduojama naujame profilio puslapyje.

Papildome Django User modelį nuotraukos lauku models.py:
```python
from django.contrib.auth.models import AbstractUser

class CustomUser(AbstractUser):
    photo = models.ImageField(default="profile_pics/default.png", upload_to="profile_pics")
```
Įvykdome migracijas

Paredaguojame vartotojo redagavimo formą forms.py:

```python
from django import forms
from .models import CustomUser

class CustomUserChangeForm(forms.ModelForm):
    class Meta:
        model = CustomUser
        fields = ['first_name', 'last_name', 'email', 'photo']
```

Sutikriname, ar niekas nepapasikeitė (neturėtų) views.py:
```python
from django.contrib.auth.mixins import LoginRequiredMixin
from .models import Task, CustomUser
from .forms import CustomUserChangeForm

class ProfileUpdateView(LoginRequiredMixin, generic.UpdateView):
    form_class = CustomUserChangeForm
    template_name = 'profile.html'
    success_url = reverse_lazy('profile')

    def get_object(self, queryset=None):
        return self.request.user
```

Ir library/urls:
```python
path('profile/', views.ProfileUpdateView.as_view(), name='profile'),
```

Taip pat profile.html:
```html
{% extends "base.html" %}

{% block "title" %}Profile{% endblock %}

{% block "content" %}
<div class="container mt-5">
    <div class="row justify-content-center">
        <div class="col-md">
            <p><strong>Username: </strong>{{ user.username }}</p>
            <p><strong>First Name: </strong>{{ user.first_name }}</p>
            <p><strong>Last Name: </strong>{{ user.last_name }}</p>
            <p><strong>Email: </strong>{{ user.email }}</p>
            <h2 class="mb-4 text-center">Profile</h2>
            <form method="post" enctype="multipart/form-data">
                {% csrf_token %}
                {% load crispy_forms_tags %}
                {{ form | crispy }}
                <button type="submit" class="btn btn-primary w-100">Update</button>
            </form>
        </div>
    </div>
</div>
{% endblock %}
```
Atkreipkite dėmesį, kad tam, kad forma priimtu nuotrauką, į form tag'ą reikia įrašyti enctype="multipart/form-data".


Ir base.html:
```html
<li class="nav-item"><a class="nav-link" href="{% url 'profile' %}">
<svg class="bi bi-person" width="1.5em" height="1.5em" viewBox="0 0 16 16" fill="currentColor"
     xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd"
          d="M13 14s1 0 1-1-1-4-6-4-6 3-6 4 1 1 1 1h10zm-9.995-.944v-.002.002zM3.022 13h9.956a.274.274 0 00.014-.002l.008-.002c-.001-.246-.154-.986-.832-1.664C11.516 10.68 10.289 10 8 10c-2.29 0-3.516.68-4.168 1.332-.678.678-.83 1.418-.832 1.664a1.05 1.05 0 00.022.004zm9.974.056v-.002.002zM8 7a2 2 0 100-4 2 2 0 000 4zm3-2a3 3 0 11-6 0 3 3 0 016 0z"
          clip-rule="evenodd"/>
</svg>
{{ user.get_username }}</a></li>
```

Kad programa dabar prisijungimui naudotų mūsų naują vartotoją, settings.py įrašome:
```python
AUTH_USER_MODEL = 'library.CustomUser'
```

Taip pat teks patobulinti vartotojo registraciją, kad naudotų mūsų naują vartotoją.

Tam faile įdedame naują vartotojo kūrimo formą forms.py:
```python
from .models import CustomUser
from django.contrib.auth.forms import UserCreationForm

class CustomUserCreateForm(UserCreationForm):
    class Meta:
        model = CustomUser
        fields = ['username', 'email', 'password1', 'password2']
```

Taip pat perrašome registracijos view'są, kad naudotų naują formą:
```python
from .forms import CustomUserCreateForm

class SignUpView(generic.CreateView):
    form_class = CustomUserCreateForm
    template_name = "signup.html"
    success_url = reverse_lazy("login")
```

Taip pat reikės pakoreguoti modelius, kurie turi ryšį su vartotoju models.py:
```python
class BookInstance(models.Model):
    uuid = models.UUIDField(default=uuid.uuid4)
    book = models.ForeignKey(to="Book", on_delete=models.SET_NULL, null=True, blank=True, related_name="instances")
    due_back = models.DateField("Available On", null=True, blank=True)
    reader = models.ForeignKey(to="library.CustomUser", verbose_name="Reader", on_delete=models.SET_NULL, null=True, blank=True)

    LOAN_STATUS = (
        ('d', 'Administered'),
        ('t', 'Taken'),
        ('a', 'Available'),
        ('r', 'Reserved'),
    )

    status = models.CharField(max_length=1, choices=LOAN_STATUS, blank=True, default="d")

    def is_overdue(self):
        return self.due_back and timezone.now().date() > self.due_back

    def __str__(self):
        return str(self.uuid)


class BookReview(models.Model):
    book = models.ForeignKey(to="Book", verbose_name="Book", on_delete=models.SET_NULL, null=True, blank=True,
                             related_name="reviews")
    reviewer = models.ForeignKey(to="library.CustomUser", verbose_name="Reviewer", on_delete=models.SET_NULL, null=True, blank=True)
    date_created = models.DateTimeField(verbose_name="Date Created", auto_now_add=True)
    content = models.TextField(verbose_name="Content", max_length=2000)

    class Meta:
        verbose_name = "Book Review"
        verbose_name_plural = 'Book Reviews'
        ordering = ['-date_created']
```
Nuo šio momento gali nepavykti įvykdyti migracijų, nes visi ryšiai į vartotoją dabar turi rodyti į naują vartotoją. Paprasčiausias sprendimas - iš naujo sukurti duomenų bazę (taip prarasime visus joje esančius duomenis). Tam reikės ištrinti patį duomenų bazės failą (db.sqlite3) ir failus, esančius kataloge library/migrations(išskyrus __init__.py failą!). Taip pat pridėtus failus media kataloge.

Dabar atliekame migracijas ir iš naujo įrašome (importuojame) duomenis į duomenų bazę.

Kad matytume naujo vartotojo rodinį admin puslapyje, reikės registruoti jį admin.py, :
```python
from django.contrib.auth.admin import UserAdmin
from .models import CustomUser

class CustomUserAdmin(UserAdmin):
    fieldsets = UserAdmin.fieldsets + (
        ('Additional Info', {'fields': ('photo',)}),
    )

admin.site.register(CustomUser, CustomUserAdmin)
```

Tam, kad profilyje matytume ir priskirtą nuotrauką:

```html
    <img class="rounded-circle account-img" style="width: 300px" src="{{ user.photo.url }}">
```

Kad vartotojui nepriskyrus jokios nuotraukos, būtų rodoma numatytoji, į media/profile_pics katalogą įdėkite failą default.png (numatytąjį paveikslėlį)

# ALTERNATYVA:
Šioje paskaitoje pateiktus žingsnius galima išspręsti ir kitaip: sukūrus papildomą Profilio modelį, turintį OneToOne ryšį su vartotoju:

Sukuriame naują modelį faile models.py:
```python
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(to=User, on_delete=models.CASCADE)
    photo = models.ImageField(verbose_name="Nuotrauka", upload_to="profile_pics", null=True, blank=True)

    def __str__(self):
        return f"{self.user.username} profilis"
```

##Dabar padarysime, kad sukūrus vartotoją, būtų automatiškai sukurtas jo profilis.
**Dėmesio:** Prieš vartotojo ir profilio susiejimą, per admin puslapį rankiniu būdu kiekvienam vartotojui priskirkite profilį. Jeigu turite daug profilių, galima automatizuoti per django shell'ą (python manage.py shell) leidžiant nesudėtingą skriptą:

```bash
>>> from django.contrib.auth.models import User
>>> from library.models import Profile
>>>
>>> for user in User.objects.all():
...     try:
...         profile = Profile(user=user)
...         profile.save()
...     except:
...         pass
``` 

Sukuriame failą library/signals.py:
```python
from django.db.models.signals import post_save  # signalas (būna įvairių)
from django.contrib.auth.models import User     # siuntėjas
from django.dispatch import receiver            # priėmėjas (dekoratorius)
from .models import Profile

# Sukūrus vartotoją automatiškai sukuriamas ir profilis.
@receiver(post_save, sender=User) # jeigu išsaugojamas User objektas, inicijuojama f-ja po dekoratoriumi
def create_profile(sender, instance, created, **kwargs): # instance yra ką tik sukurtas User objektas.
    if created:
        Profile.objects.create(user=instance)


# Pakoregavus vartotoją, išsaugomas ir profilis
@receiver(post_save, sender=User)
def save_profile(sender, instance, **kwargs):
    instance.profile.save()
```

Jei nėra, sukuriame failą library/apps.py:
```python
from django.apps import AppConfig

class LibraryConfig(AppConfig):
    name = 'library'

    def ready(self):
        from .signals import create_profile, save_profile
```

Susikuriame naują vartotoją per registracijos formą ir pasitikrinkite, ar automatiškai susikūrė jo profilis. Taip pat, ar profilio puslapyje matoma jo informacija (default nuotrauka).

Susikuriame vartotojo ir profilio atnaujinimo formas faile library/forms.py:
```python
from .models import Profile
from django import forms
from django.contrib.auth.models import User

class BookReviewForm(forms.ModelForm):
    class Meta:
        model = BookReview
        fields = ['content']

class UserChangeForm(forms.ModelForm):
    class Meta:
        model = User
        fields = ['first_name', 'last_name', 'email']

class ProfileChangeForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ['photo']
```

Pakeičiame profilio rodinį taip, kad į puslapį būtų užkrautos abi anksčiau sukurtos formos, kartu su prieš tai buvusiais įrašais. Abi jas validavus, jos abi išsaugomos, pranešama apie sėkmingą atnaujinimą ir gražinama į tą patį puslapį. Faile views.py:
```python
from .forms import BookReviewForm, UserChangeForm, ProfileChangeForm
from django.contrib.auth.decorators import login_required

@login_required
def profile(request):
    u_form = UserChangeForm(request.POST or None, instance=request.user)
    p_form = ProfileChangeForm(request.POST or None, request.FILES, instance=request.user.profile)
    if u_form.is_valid() and p_form.is_valid():
        u_form.save()
        p_form.save()
        return redirect("profile")

    context = {
        'u_form': u_form,
        'p_form': p_form,
    }
    return render(request, template_name="profile.html", context=context)
```

Sukuriame/atnaujiname puslapį profile.html:
```html
{% extends "base.html" %}

{% block "title" %}Profilis{% endblock %}

{% block "content" %}
{% if user.profile.photo %}
<img src="{{ user.profile.photo.url }}" class="rounded-circle">
{% endif %}
<p>Vartotojas: {{ user.username }}</p>
<p>Vardas: {{ user.first_name }}</p>
<p>Pavardė: {{ user.last_name }}</p>
<p>El. paštas: {{ user.email }}</p>

<hr>
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {% load crispy_forms_tags %}
    {{ u_form | crispy }}
    {{ p_form | crispy }}
    <button class="btn btn-secondary" type="submit">Saugoti</button>
</form>
{% endblock %}
```

Pakeičiame kelią library/urls.py:

```python
from . import views

    path("profile/", views.profile, name="profile"),
```

Dabar galime vartotojo nuotraukas atvaizduoti ir puslapiuose, kurie turi ryšį su vartotoju, pavyzdžiui faile book.html, prie kiekvieno komentaro:
```html
{% for review in book.reviews.all %}
<p>
    {% if review.reviewer.profile.photo %}
    <img src="{{ review.reviewer.profile.photo.url }}" class="rounded-circle" style="width: 30px">
    {% endif %}
    <b>{{ review.reviewer }}</b>, <em>{{ review.date_created }}</em>
</p>
<p>{{ review.content }}</p>
<hr>
{% empty %}
<p>Nėra komentarų</p>
{% endfor %}
```

# Automatiškai sumažiname ir atvaizduojame nuotraukas:

Profilio modelyje perrašome save metodą. Faile models.py:
```python
from PIL import Image

class CustomUser(AbstractUser):
    photo = models.ImageField(default="profile_pics/default.png", upload_to="profile_pics")

    def save(self, *args, **kwargs):
        super().save(*args, **kwargs)
        if self.photo:
            img = Image.open(self.photo.path)
            min_side = min(img.width, img.height)
            left = (img.width - min_side) // 2
            top = (img.height - min_side) // 2
            right = left + min_side
            bottom = top + min_side
            img = img.crop((left, top, right, bottom))
            img = img.resize((300, 300), Image.LANCZOS)
            img.save(self.photo.path)
``` 

Dabar, prisegus naują failą profilyje, jis bus automatiškai sumažinamas iki 300x300 taškų.

Dabar galime vartotojo nuotraukas atvaizduoti ir puslapiuose, kurie turi ryšį su vartotoju, pavyzdžiui faile book.html, prie kiekvieno komentaro:
```html
<h2>Komentarai:</h2>
<br/>
{% if book.reviews.all %}
{% for review in book.reviews.all %}
<p>
    <img class="rounded-circle account-img" style="width: 30px" src="{{ review.reviewer.photo.url }}">
    <strong>{{ review.reviewer }}</strong>, <em>{{ review.date_created }}</em>
</p>
<p>{{ review.content }}</p>
<hr>
{% endfor %}
{% else %}
<p>Komentarų nėra</p>
{% endif %}
```

Senoji šios paskaitos versija:
https://github.com/robotautas/kursas/wiki/Django:-Vartotojo-profilio-puslapis


 ## Užduotis
Tęsti kurti Django užduotį – [Autoservisas](https://github.com/robotautas/kursas/wiki/Django-u%C5%BEduotis:-Autoservisas):
* Papildyti Django vartotojo modelį photo lauku (per Abstract User).
* Sukurti naują profilio puslapį, kuriame galima redaguoti vartotojo informaciją (el. paštą, vardą, pavardę), pakeisti nuotrauką.
* Pakoreguoti registraciją, kad registruotų naują vartotoją (CustomUser).
* Padaryti, kad prisegta profilio nuotrauka būtų automatiškai sumažinama iki norimo dydžio ir būtų kvadratinė (pagal dizainą).
* Padaryti, kad vartotojo nuotrauka būtų matoma profilio puslapyje.
* Padaryti, kad vartotojo nuotrauka būtų matoma prie kiekvieno užsakymo ir vartotojo komentarų.


[Atsakymas](https://github.com/DonatasNoreika/autoservisas)