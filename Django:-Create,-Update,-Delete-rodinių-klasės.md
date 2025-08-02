# Create, Update, Delete rodinių klasės

Šioje paskaitoje prisiminsime ListView, DetailView. Ir papildomai išmoksime kurti class-based view'sus CreateView, UpdateView, DeleteView.

Tam vartotojui pridėsime papildomą lauką is_employee, kuris nurodys kad šis vartotojas yra darbuotojas/administratius. Prisijungęs (ne per admin) jis galės administruoti knygų egzempliorius: visus juos peržiūrėti. Taip pat kurti, redaguoti, trinti per svetainę (ne per admin).

## ListView klasė

ListView jau žinome. Jį papildome įtraukdami paveldimą UserPassesMixin klasę. Ji į rodinį praleisti tik tuo atveju, jei vartotojas atitinka tam tikrus reikalavimus (tam skirtas test_func metodas, kurį reikia perrašyti, grąžina True):

```python
from django.views import generic
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin

class BookInstanceDetailView(LoginRequiredMixin, UserPassesTestMixin, generic.DetailView):
    model = BookInstance
    context_object_name = "instance"
    template_name = "instance.html"

    def test_func(self):
        return self.request.user.is_employee
```

Sukuriame path, faile library/urls:
```python
    path("instances/", views.BookInstanceListView.as_view(), name="instances"),
```

Sukuriame html, faile instances.html:

```html
{% extends "base.html" %}
{% block "title" %}Knygų egzemplioriai{% endblock%}
{% block "content" %}
<a class="btn btn-secondary btn-sm mt-1 mb-1" href="{% url 'instance_create' %}">Naujas egzempliorius</a>
{% for instance in instances %}
<a href="{% url 'instance' instance.pk %}">
    <p>{{ instance.book }} - {{ instance.uuid }}
        <span class="{% if instance.is_overdue %}text-danger{% endif %}">({{ instance.due_back }}, {{ instance.get_status_display }})</span>
    </p>
</a>
{% endfor%}
{% endblock%}
```

Į svetainės meniu įdedame Egzempliorių administravimo nuorodą, kuri matoma tik darbuotojui. base.html:
```python
            {% if user.is_employee %}
            <li class="nav-item">
                <a class="nav-link" href="{% url 'instances' %}">Administration</a>
            </li>
            {% endif %}
```
## DetailView klasė

Padarome, kad paspaudus ant egzemplioriaus, užeitų į jo išsamų aprašymą:

Papildome views.py:
```python
from django.views import generic
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin

class BookInstanceDetailView(LoginRequiredMixin, UserPassesTestMixin, generic.DetailView):
    model = BookInstance
    context_object_name = "instance"
    template_name = "instance.html"

    def test_func(self):
        return self.request.user.profile.is_employee
```

Sukuriame path, faile library/urls:
```python
    path("instances/<int:pk>", views.BookInstanceDetailView.as_view(), name="instance"),
```

Sukuriame html. Jei objekto pavadinimas nenurodytas, jo laukus pasiekiame per object.. Faile instance.html.html:

```html
{% extends "base.html" %}
{% block "title" %}Knygų egzempliorius{% endblock%}
{% block "content" %}
<h1 class="display-5">Knyga "{{ instance.book.title }}"</h1>
<p><strong>UUID: </strong>{{ instance.uuid }}</p>
<p><strong>Skaitytojas: </strong>
    <img class="rounded-circle account-img" style="width: 30px" src="{{ instance.reader.profile.photo.url }}">
    {{ instance.reader }}
</p>
<p><strong>Bus prieinama: </strong><span class="{% if instance.is_overdue %}text-danger{% endif %}">{{ instance.due_back }}</span></p>
<p><strong>Būsena: </strong>{{ instance.get_status_display }}</p>
{% endblock%}
```

## CreateView klasė
Dabar padarysime, kad prisijungęs darbuotojas galėtų pridėti (sukurti) naują knygos egzempliorių:

Iš pradžių sukuriame formą forms.py:

```python
class InstanceCreateUpdateForm(forms.ModelForm):
    class Meta:
        model = BookInstance
        fields = ['book', 'reader', 'due_back', 'status']
        widgets = {'due_back': forms.DateInput(attrs={'type': 'date'})}
```
Atkreipkite dėmesį, kaip nustatyta, kad kad formoje, įvedant datą, būtų matomas kalendorius (laikrodis), kad vartotojui būtų patogiau įvesti datą. Jei lauke norite nustatyti DateTime lauką, tai yra ir datą ir laiką, DateInput klasėje input_type reikšmę pakeiskite iš 'date' į "datetime-local".

Taip pat svarbu, kad tiek modelio kūrimui, tiek redagavimui galima naudoti tą pačią formą ir tą patį html šabloną.

Sukuriame naują view'są views.py:
```python
class BookInstanceCreateView(LoginRequiredMixin, UserPassesTestMixin, generic.CreateView):
    model = BookInstance
    template_name = "instance_form.html"
    form_class = InstanceCreateUpdateForm
    # fields = ['book', 'reader', 'due_back', 'status']
    success_url = "/library/instances/"

    def test_func(self):
        return self.request.user.profile.is_employee
```

Jei sukūrimo metu prie modeliui reikėtų automatiškai priskirti prisijungusį vartotoją, reikėtų perrašyti ir form_valid funkciją, pvz:

```python
    def form_valid(self, form):
        form.instance.user = self.request.user
        form.save()
        return super().form_valid(form)
```

Sukuriame path, faile library/urls:
```python
    path('instances/new', views.BookInstanceCreateView.as_view(), name='instance_new'),
```

Prie knygos egzemplioriaus pridedame metodą:
```python
    def get_absolute_url(self):
        """Nurodo konkretaus aprašymo galinį adresą"""
        return reverse('book-detail', args=[str(self.id)])
```

Sukuriame html, faile instance_form.html:
```python
{% extends "base.html" %}
{% block "title" %}Egzemplioriaus kūrimas/redagavimas{% endblock%}

{% block "content" %}
<div class="content-section">
    <form method="POST">
    {% csrf_token %}
    {% load crispy_forms_tags %}
        <legend class="border-bottom mb-4">Knygos Egzemplioriaus kūrimas/redagavimas</legend>
        {{ form|crispy }}
        <div class="form-group">
            <button class="btn btn-outline-info" type="submit">Išsaugoti</button>
        </div>
    </form>
</div>
{% endblock %}
```

Įdedame į instances.html įdedame mygtuką:
```python
<a class="btn btn-secondary btn-sm mt-1 mb-1" href="{% url 'instance_new' %}">Naujas egzempliorius</a>
```

PAPILDOMAI:

Jei CreateView view'e prireiktų į formą įdėti kintamąjį (id lauką) iš URL adreso, galime padaryti pavyzdžiui taip:

```python
def form_valid(self, form):
    form.instance.reader = User.objects.get(pk=self.kwargs['pk'])
    return super().form_valid(form)    
```

## UpdateView klasė

Kad knygos įrašą leistų atnaujinti tik tam vartotojui, kuris yra nurodytas jos reader lauke, paveldime UserPassesTestMixin ir perrašome metodą test_func, kuris gražina True tik tuomet, kai reader laukas sutampa su prisijungusiu vartotoju.
```python
from django.views import generic
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib.auth.mixins import UserPassesTestMixin

class BookByUserUpdateView(LoginRequiredMixin, UserPassesTestMixin, UpdateView):
    model = BookInstance
    fields = ['book', 'due_back']
    success_url = "/library/instances/"
    template_name = 'instance_form.html'

    def form_valid(self, form):
        form.instance.reader = self.request.user
        return super().form_valid(form)

    def test_func(self):
        instance = self.get_object()
        return instance.reader == self.request.user
```

Sukuriame path, faile library/urls:
```python
    path('instances/<int:pk>/update', views.BookInstanceUpdateView.as_view(), name='instance_update'),
```

Įdedame atnaujinimo nuorodą į failą user_book.html:
```html
{% extends "base.html" %}

{% block "title" %}Knygų egzemplioriai{% endblock%}

{% block "content" %}

<a class="btn btn-secondary btn-sm mt-1 mb-1" href="{% url 'instance_new' %}">Naujas egzempliorius</a>
<br>
<br>
<h1>Egzemplioriai:</h1>
{% for instance in instances %}
<p><a href="{% url 'instance' instance.pk %}">{{ instance.book }}</a> - {{ instance.uuid }}<span class="{% if instance.is_overdue %}text-danger{% endif %}"> ({{ instance.due_back }},
    {{ instance.get_status_display }})</span></p>
{% if instance.reader == user %}
<div>
    <a class="btn btn-secondary btn-sm mt-1 mb-1" href="{% url 'instance_update' instance.id %}">Redaguoti</a>
</div>
{% endif %}
<hr>

{% endfor %}
{% endblock %}
```

PAPILDOMAI:
Jei reikėtų grįžti į to paties objekto DetailView, tuomet į views.py rodinį reikėtų įdėti:

```python
    def get_success_url(self):
        return reverse("order", kwargs={"pk": self.kwargs['pk']})
```

ARBA:

```python
    def get_success_url(self):
        return reverse("order", kwargs={"pk": self.get_object().order.pk})
```

## DeleteView klasė
```python
from django.views import generic
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib.auth.mixins import UserPassesTestMixin

class BookInstanceDeleteView(LoginRequiredMixin, UserPassesTestMixin, generic.DeleteView):
    model = BookInstance
    success_url = "/library/instances/"
    context_object_name = "instance"
    template_name = 'instance_delete.html'

    def test_func(self):
        instance = self.get_object()
        return instance.reader == self.request.user
```

Sukuriame path, faile library/urls:
```python
    path('instances/<int:pk>/delete', views.BookInstanceDeleteView.as_view(), name='instance_delete'),
```

Sukuriame html, faile user_book_delete.html:
```html
{% extends "base.html" %}
{% block "title" %}Egzemplioriaus trynimas{% endblock%}
{% block "content" %}
<div class="content-section">
    <form method="POST">
        {% load crispy_forms_tags %}
        {% csrf_token %}
        <fieldset class="form-group">
        <legend class="border-bottom mb-4">Ištrinti egzempliorių</legend>
            <h2>Ar tikrai norite ištrinti knygos egzempliorių {{ instance.uuid }}?</h2>
        </fieldset>
        <div class="form-group">
            <button class="btn btn-outline-danger" type="submit">Taip, ištrinti</button>
            <a class="btn btn-outline-secondary" href="{% url 'instances' %}">Atšaukti</a>
        </div>
    </form>
</div>
{% endblock %}
```

Įdedame trynimo nuorodą į failą instances.html:
```html
{% extends "base.html" %}

{% block "title" %}Mano Knygos{% endblock%}

{% block "content" %}

<a class="btn btn-secondary btn-sm mt-1 mb-1" href="{% url 'instance_new' %}">Naujas egzempliorius</a>
<br>
<br>
<h1>Egzemplioriai:</h1>
{% for instance in instances %}
<p><a href="{% url 'instance' instance.pk %}">{{ instance.book }}</a> - {{ instance.uuid }}<span class="{% if instance.is_overdue %}text-danger{% endif %}"> ({{ instance.due_back }},
    {{ instance.get_status_display }})</span></p>
{% if instance.reader == user %}
<div>
    <a class="btn btn-secondary btn-sm mt-1 mb-1" href="{% url 'instance_update' instance.id %}">Redaguoti</a>
    <a class="btn btn-danger btn-sm mt-1 mb-1" href="{% url 'instance_delete' instance.id %}">Ištrinti</a>
</div>
{% endif %}
<hr>

{% endfor %}
{% endblock %}
```

## Kaip padaryti patogesnį datos/laiko įvedimą (datepicker)

models.py faile, modelyje turi būti DateField (arba DateTimeField?):
```python
class BookInstance(models.Model):
    uuid = models.UUIDField(default=uuid.uuid4)
    book = models.ForeignKey(to="Book", verbose_name="Knyga", on_delete=models.CASCADE, related_name="instances")
    due_back = models.DateField(verbose_name="Bus prieinama", null=True, blank=True)
    reader = models.ForeignKey(to=User, on_delete=models.SET_NULL, null=True, blank=True)
```

view.py faile, CreateView klasėje:
```python
class BookInstanceCreateView(LoginRequiredMixin, generic.CreateView):
    model = BookInstance
    # fields = ['book', 'due_back']
    success_url = "/library/instances/"
    template_name = 'instance_form.html'
    form_class = InstanceForm

    def form_valid(self, form):
        form.instance.reader = self.request.user
        return super().form_valid(form)
```

forms.py faile, nauja forma ir papildoma klasė:
```python
from .models import BookReview, Profilis, BookInstance

class UserBookCreateForm(forms.ModelForm):
    class Meta:
        model = BookInstance
        fields = ['book', 'reader', 'due_back']
        widgets = {'reader': forms.HiddenInput(), 'due_back': forms.DateInput(attrs={'type': 'date'})}
```

Dėmesio: jei lauke norite nustatyti DateTime lauką, tai yra ir datą ir laiką, DateInput klasėje input_type reikšmę pakeiskite iš 'date' į "datetime-local".

instance_form.html faile:

```html
{% extends "base.html" %}
{% block "title" %}Egzemplioriaus kūrimas/redagavimas{% endblock%}

{% block "content" %}
<div class="content-section">
    <form method="POST">
    {% csrf_token %}
    {% load crispy_forms_tags %}
        <legend class="border-bottom mb-4">Knygos Egzemplioriaus kūrimas/redagavimas</legend>
        {{ form|crispy }}
        <div class="form-group">
            <button class="btn btn-outline-info" type="submit">Išsaugoti</button>
        </div>
    </form>
</div>
{% endblock %}
```

[Šio patarimo nuoroda](https://webpedia.net/how-to-use-datepicker-in-django)

 ## Užduotis
Tęsti kurti Django užduotį – [Autoservisas](https://github.com/robotautas/kursas/wiki/Django-u%C5%BEduotis:-Autoservisas):
* Jei reikia, perdaryti vartotojo užsakymų puslapius į ListView ir DetailView klases.
* Padaryti, kad prisijungęs vartotojas galėtų kurti naujus užsakymus (be eilučių, tik pasirinkęs automobilį ir terminą). Panaudoti CreateView
* Padaryti, kad prisijungęs vartotojas galėtų redaguoti savo užsakymus. Panaudoti UpdateView
* Padaryti, kad prisijungęs vartotojas galėtų ištrinti savo užsakymus. Panaudoti DeleteView
* Padaryti, kuriant arba redaguojant užsakymą, datą ir laiką leistų pasirinkti kalendoriuje/laikrodyje (datetimepicker)

 ## Papildoma užduotis
* Padaryti, kad vartotojas galėtų savo užsakyme įvesti eilutes (pasirinktas paslaugas ir kiekius). Papildomai - padaryti, kad šias eilutes galima būtų redaguoti/ištrinti.


[Atsakymas](https://github.com/DonatasNoreika/autoservisas)