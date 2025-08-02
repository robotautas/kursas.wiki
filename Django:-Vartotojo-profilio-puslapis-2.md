# Sukuriame Profilio 

## Crispy Formos

Vartotojo profilyje naudosime Crispy formas. Crispy leidžia pritaikyti Bootstrap dizainą automatinėms Django formoms.

Jei dirbame su **Bootstrap4** (tai galima pasižiūrėti base.html failo viršuje):

Reikės įsidiegti tai:
```console
pip install django-crispy-forms crispy-bootstrap4
```

Į settings.py įdėti:
```python
INSTALLED_APPS = [
    'tinymce',
    'library',
    'crispy_forms',
    'crispy_bootstrap4',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

settings.py gale:
```python
CRISPY_TEMPLATE_PACK = 'bootstrap4'
```

Jei dirbame su **Bootstrap5**:

Reikės įsidiegti tai:
```console
pip install django-crispy-forms crispy-bootstrap5
```

```python
INSTALLED_APPS = [
    'tinymce',
    'library',
    'crispy_forms',
    'crispy_bootstrap5',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

settings.py gale:
```python

CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"
CRISPY_TEMPLATE_PACK = 'bootstrap5'
```

Padarysime, kad prie vartotojo leistų prisegti nuotrauką. Ši informacija bus atvaizduojama naujame profilio puslapyje.

Papildome Django User modelį nuotraukos lauku models.py:
```python
from django.contrib.auth.models import AbstractUser

class CustomUser(AbstractUser):
    photo = models.ImageField(default="profile_pics/default.png", upload_to="profile_pics")
```

Įdėdame vartotojo redagavimo formą į forms.py:

```python
from django import forms
from .models import CustomUser

class CustomUserChangeForm(forms.ModelForm):
    class Meta:
        model = CustomUser
        fields = ['username', 'email', 'first_name', 'last_name', 'photo']
```

Sukuriame rodinį faile views.py:
```python
from django.contrib.auth.mixins import LoginRequiredMixin
from .models import Task, CustomUser
from .forms import CustomUserChangeForm

class ProfileUpdateView(LoginRequiredMixin, generic.UpdateView):
    model = CustomUser
    form_class = CustomUserChangeForm
    template_name = 'profile.html'
    success_url = reverse_lazy('profile')
    context_object_name = "user"

    def get_object(self, queryset=None):
        return self.request.user
```

Įdedame naują urls'ą į library/urls:
```python
    path('profile/', views.profile, name='profile'),
```

Galiausiai sukuriame naują profile.html:
```html
{% extends "base.html" %}

{% block "title" %}Profile{% endblock %}

{% block "content" %}
<div class="container mt-5">
    <div class="row justify-content-center">
        <div class="col-md-4">
            <img class="rounded-circle account-img" style="width: 300px" src="{{ user.photo.url }}">
            <h2 class="mb-4 text-center">Profile</h2>
            <img class="rounded-circle account-img" style="width: 100px" src="{{ task.user.photo.url }}">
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

Įdedame naują nuorodą (href="{% url 'profile' %}") į meniu, paveikslėlio ir vartotojo vardo tage, faile base.html:
```html
<nav class="navbar navbar-expand-sm bg-dark navbar-dark">
    <div class="container-fluid">
        <ul class="navbar-nav">
            <li class="nav-item">
                <a class="nav-link active" href="{% url 'index' %}">HOME</a>
            </li>
            <li class="nav-item">
                <a class="nav-link active" href="{% url 'authors' %}">Autoriai</a>
            </li>
            <li class="nav-item">
                <a class="nav-link active" href="{% url 'books' %}">Knygos</a>
            </li>
            {% if user.is_authenticated %}
            <li class="nav-item"><a class="nav-link" href="{% url 'profile' %}">
                <svg class="bi bi-person" width="1.5em" height="1.5em" viewBox="0 0 16 16" fill="currentColor"
                     xmlns="http://www.w3.org/2000/svg">
                    <path fill-rule="evenodd"
                          d="M13 14s1 0 1-1-1-4-6-4-6 3-6 4 1 1 1 1h10zm-9.995-.944v-.002.002zM3.022 13h9.956a.274.274 0 00.014-.002l.008-.002c-.001-.246-.154-.986-.832-1.664C11.516 10.68 10.289 10 8 10c-2.29 0-3.516.68-4.168 1.332-.678.678-.83 1.418-.832 1.664a1.05 1.05 0 00.022.004zm9.974.056v-.002.002zM8 7a2 2 0 100-4 2 2 0 000 4zm3-2a3 3 0 11-6 0 3 3 0 016 0z"
                          clip-rule="evenodd"/>
                </svg>
                {{ user.get_username }}</a></li>
            <li class="nav-item">
                <a class="nav-link active" href="{% url 'mybooks' %}">Mano knygos</a>
            </li>
            <li class="nav-item">
                <form method="post" action="{% url 'logout' %}">
                    {% csrf_token %}
                    <button class="nav-link active" type="submit">Atsijungti</button>
                </form>
            </li>
            {% else %}
            <li class="nav-item">
                <a class="nav-link active" href="{% url 'login' %}">Prisijungti</a>
            </li>
            <li class="nav-item">
                <a class="nav-link active" href="{% url 'register' %}">Registruotis</a>
            </li>
            {% endif %}
            <li>
                <form action="{% url 'search' %}" method="get" class="form-inline my-2 my-md-0">
                    <input name="query" class="form-control" type="text" placeholder="Paieška">
                </form>
            </li>
        </ul>
    </div>
</nav>
```

Nepamirštame migracijų!

Kad vartotojui nepriskyrus jokios nuotraukos, būtų rodoma numatytoji, į media katalogą įdėkite failą default.png (numatytąjį paveikslėlį)

# Susiejame vartotoją su profiliu

Šiame skyriuje padarysime, kad sukūrus vartotoją, būtų automatiškai sukurtas jo profilis.

**Dėmesio:** Prieš vartotojo ir profilio susiejimą, per admin puslapį rankiniu būdu kiekvienam vartotojui priskirkite profilį. Jeigu turite daug profilių, galima automatizuoti per django shell'ą (python manage.py shell) leidžiant nesudėtingą skriptą:

```bash
>>> from django.contrib.auth.models import User
>>> from library.models import Profile
>>>
>>> for u in User.objects.all():
...     try:
...         profile = Profile(user=u)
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

# Padarome profilio puslapį redaguojamą



Susikuriame vartotojo ir profilio atnaujinimo formas faile library/forms.py:
```python
from .models import Profile
from django import forms
from django.contrib.auth.models import User

class BookReviewForm(forms.ModelForm):
    class Meta:
        model = BookReview
        fields = ['content']

class UserUpdateForm(forms.ModelForm):
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ['email', 'first_name', 'last_name']


class ProfileUpdateForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ['photo']
```

Pakeičiame profilio rodinį taip, kad į puslapį būtų užkrautos abi anksčiau sukurtos formos, kartu su prieš tai buvusiais įrašais. Abi jas validavus, jos abi išsaugomos, pranešama apie sėkmingą atnaujinimą ir gražinama į tą patį puslapį. Taip pat tikrinama, ar naujas email nėra tuščias ar užimtas. Faile views.py:
```python
from .forms import BookReviewForm, UserUpdateForm, ProfileUpdateForm

@login_required
def profile(request):
    if request.method == "POST":
        u_form = UserUpdateForm(request.POST, instance=request.user)
        p_form = ProfileUpdateForm(request.POST, request.FILES, instance=request.user.profile)
        new_email = request.POST['email']
        if new_email and request.user.email != new_email and User.objects.filter(email=new_email).exists():
            messages.error(request, f'Vartotojas su el. paštu {new_email} jau užregistruotas!')
            return redirect('profile')
        if u_form.is_valid() and p_form.is_valid():
            u_form.save()
            p_form.save()
            messages.success(request, f"Profilis atnaujintas")
            return redirect('profile')


    u_form = UserUpdateForm(instance=request.user)
    p_form = ProfileUpdateForm(instance=request.user.profile)
    context = {
        'u_form': u_form,
        'p_form': p_form,
    }
    return render(request, "profile.html", context=context)
```

Atnaujiname puslapį profile.html:
```html
{% extends "base.html" %}
{% block "title" %}Vartotojo profilis{% endblock %}

{% block "content" %}
<div class="content-section">
    <img class="rounded-circle account-img" src="{{ user.profile.photo.url }}">
    <h2 class="account-heading">{{ user.username }}</h2>
    <p class="text-secondary">{{ user.email }}</p>
    <p class="text-secondary">Vardas: {{ user.first_name }}</p>
    <p class="text-secondary">Pavardė: {{ user.last_name }}</p>
    <form method="POST" enctype="multipart/form-data">
        {% load crispy_forms_tags %}
        {% csrf_token %}
        <fieldset>
            <legend class="border-bottom mb-4">Profilio info</legend>
            {{ u_form|crispy }}
            {{ p_form|crispy }}
        </fieldset>
        <div class="form-group">
            <button class="btn btn-outline-info" type="submit">Atnaujinti</button>
        </div>
    </form>
</div>
{% endblock %}
```

# Automatiškai sumažiname ir atvaizduojame nuotraukas:

Profilio modelyje perrašome save metodą. Faile models.py:
```python
from PIL import Image

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    photo = models.ImageField(default="default.png", upload_to="profile_pics")

    def __str__(self):
        return f"{self.user.username} profilis"

    def save(self, *args, **kwargs):
        super().save(*args, **kwargs)
        img = Image.open(self.photo.path)
        if img.height > 300 or img.width > 300:
            output_size = (300, 300)
            img.thumbnail(output_size)
            img.save(self.photo.path)

``` 

Dabar, prisegus naują failą profilyje, jis bus automatiškai sumažinamas iki 300x300 taškų.

Dabar galime vartotojo nuotraukas atvaizduoti ir puslapiuose, kurie turi ryšį su vartotoju, pavyzdžiui faile book.html, prie kiekvieno komentaro:
```html
<p><strong>Komentarai:</strong></p>
{% for review in book.reviews.all %}
<p>
<img class="rounded-circle account-img" style="width: 30px" src="{{ review.reviewer.profile.photo.url }}">
<strong>{{ review.reviewer }}</strong>, <em>{{ review.date_created }}</em>
{{ review.content }}
</p>
<hr>
{% endfor %}
```

 ## Užduotis
Tęsti kurti Django užduotį – [Autoservisas](https://github.com/robotautas/kursas/wiki/Django-u%C5%BEduotis:-Autoservisas):
* Sukurti naują su vartotoju susietą profilio modelį su nuotraukos lauku, įdėti jį į admin ir išbandyti.
* Padaryti naują profilio puslapį, kuriame būtų atvaizduojamas profilio vardas, el. pašto adresas ir nuotrauka. Jei nuotrauka neprisegta, būtų rodoma default nuotrauka (ją reikia įdėti į media katalogą).
* Padaryti, kad sukūrus vartotoją, būtų automatiškai sukurtas ir jo profilis.
* Padaryti, kad profilio puslapyje būtų galima redaguoti vartotojo informaciją, pakeisti nuotrauką.
* Padaryti, kad prisegta profilio nuotrauka būtų automatiškai sumažinama iki norimo dydžio (pagal dizainą).
* Padaryti, kad vartotojo nuotrauka būtų matoma prie kiekvieno užsakymo ir vartotojo komentarų.


[Atsakymas](https://github.com/DonatasNoreika/autoservisas)