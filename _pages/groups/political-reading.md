---
# config
layout: tagline
permalink: /groups/political-reading/
redirect_from:
    - /political-reading/
    - /reading-group/
# display
title: "Reading Group"
tagline: Engaging in ongoing political education in socialist history and thought
---
<head>
<style>
    .pic-column{
        align: right;
        width: 200px;
        height: auto;
    }
</style>
</head>

---

## Meeting Info

<section class="container">
  <div class="row">
    <div class="col-md-8" markdown="1">

Date & Time: **Every other Tuesday, 6:15-7:45pm**

Place: **Fireside Books & More (2421 Broadway, Redwood City)**

Occasionally, meetings can be held at other locations (such as Gourmet Haus Stadt). They will be noted below and on the calendar.

We highly recommend joining us in person, but you may also [join virtually on Google Meet](https://meet.google.com/yqs-mvtd-ahn).

#### What to expect

- You should usually bring your own book.
  - Please consider ordering your copy of our reads from our friendly host: Andrew and Taylor at Fireside Books & More. Visit their [website](https://firesiderwc.com/), their [bookshop.org storefront](https://bookshop.org/shop/FiresideRWC), or [email them](mailto:orders@firesiderwc.com).
  - Sometimes, the links provided will contain PDF copies of our books, and you are welcome to print them out yourself or bring an electronic reading device.
  - For short readings, printed copies may be handed out at the beginning of meetings or can be found at Fireside Books for free. We will note that printouts are available.
- Peninsula DSA's reading group sessions kick off with icebreakers to get to know your fellow comrades, followed by a guided discussion.
- Light refreshments and KN94 respirators are provided.
- If you have it, wearing DSA gear is encouraged! :rose:
- After 7:45, we almost always go to a restaurant nearby to grab dinner and socialize (typically [Gourmet Haus Stadt](https://gourmethausstaudt.com/)).

</div>
    <div class="col-md-4">
      <iframe align="right" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1392.297448639672!2d-122.2333827283639!3d37.48656626196101!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fa300197b0149%3A0x628d496358370b41!2sFireside%20Books%20%26%20More!5e1!3m2!1sen!2sus!4v1794939919067!5m2!1sen!2sus" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"></iframe>
    </div>
  </div>
</section>



## Upcoming Book Schedule

> For the winter months, we'll have a series of shorter readings:

{% for book in site.data.books.upcoming %}
    {%- include reading/book-detailed.html book=book %}
{% endfor %}



## Past Reads

{% for year in site.data.books.past %}
### {{year.year}}
    {% for book in year.books %}
        {% if book.author and book.author != blank %}
##### [{{ book.title }}]({{ book.url }}) by {{ book.author }}
            {% if book.details and book.details != blank %}
###### --- {{book.details}}
            {% endif %}
        {% else %}
##### [{{ book.title }}]({{ book.url }})
        {% endif %}
    {% endfor %}
    {% if year.pics and year.pics != blank %}
<div style="display: flex; overflow-x: auto; gap: 10px">
        {% for pic in year.pics %}
<img src="/assets/images/pages/reading-group/{{ pic.file }}" alt="{{ pic.alt }}" style="scroll-snap-align: start; height: 300px; flex-shrink: 0;">
        {% endfor %}
</div>
    {% endif %}
{% endfor %}
