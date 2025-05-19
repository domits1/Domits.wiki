# Ecoscore
<!-- TOC -->
* [Ecoscore](#ecoscore)
  * [Introduction](#introduction)
  * [The logic](#the-logic)
  * [Points theory](#points-theory)
    * [High sustainability (points 3-5)](#high-sustainability-points-3-5)
    * [Neutral sustainability (1-2)](#neutral-sustainability-1-2)
    * [Bad sustainability (0 score (counts as a negative -1)](#bad-sustainability-0-score-counts-as-a-negative--1)
  * [The formula](#the-formula)
<!-- TOC -->

## Introduction

Every property has amenities.
See the underlying class diagrams

* [Amenity class diagram](https://github.com/domits1/Domits/wiki/Amenity)

* [Property class diagram](https://github.com/domits1/Domits/wiki/Property-Class-Diagram-MermaidFlow)


## The logic
At the core of our ecoscoring system, we have thought up a simple formula.
The idea is that every amenity has a certain amount of points, and that these together build up the score.

Every amenity-category line has a base score, with the number 5 being the highest score for an amenity.
Most amenities will be scored based on their category, for simplicity.

example:

```json
{
  "id": {
    "S": "76"
  },
  "amenity": {
    "S": "Solar panels"
  },
  "category": {
    "S": "EcoFriendly"
  },
  "eco-score": {
    "N": "5"
  }
}
```

## Points theory
### High sustainability (points 3-5)
Items that actually add to the sustainability of a property.

### Neutral sustainability (1-2)
The neutral scores i.e. 1 or 2 is mostly for the sake of having base needs covered, they could inhibit guests from leaving the house too much and therefore using multiple properties at the same time. 

### Bad sustainability (0 score (counts as a negative -1)
These will be bad or high energy users, or bad for local ecology.


| Category                | Default Score | Based on entries...                                                                      |
|-------------------------|---------------|------------------------------------------------------------------------------------------|
| Travelyst certification | 60            | If receiving the travelyst certification, the accommodation gets a minimum pass.)        |
| Accessibility           | 2             | (Scores 1 for accessibility and sustainability of the property)                          |
| EcoFriendly             | 3             | (Scores range from 2–5, with 3 being average)                                            |
| Essentials              | 1             | (All scored 1 where set, based on the premise it would limit extra trips to shops)       |
| Convenience             | 3             | (EV charger = 4, others blank — 3 as compromise)                                         |
| LivingArea              | 1             | (All 1, neutral amenities)                                                               |
| FamilyFriendly          | 1             | (All 1, neutral amenities)                                                               |
| Kitchen                 | 1             | (All 1 neutral amenities)                                                                |
| Laundry                 | 0-2           | (Detergent = 0, ecodetergent = 4, washer/dryer = 0, drying rack = 2)                     |
| Outdoor                 | 0-2           | (Grill, garden, fire pit, patio — 0 to 2 (for e.g. local veggies)                        |
| Technology              | 0             | (All 0, mildly neutral/negative for eco)                                                 |
| Bathroom                | 1             | (All 0 — 3 ecological soaps)                                                             |
| Bedroom                 | 1             | (All 1 — standard furnishings)                                                           |
| Safety                  | 1             | (All 1 Smoke detector, fire extinguisher — important but eco-neutral)                    |
| ExtraServices           | 0             | (Services like housekeeping, chef, etc. — negative for staff (travel)- 0 (live-in staff) |

The formula ultimately will be as follows:

1. gather the **sum of property amenity eco-scores**
2. calculate the max score
3. the result will be a fraction between 0-1
4. multiply by 5 to make it a 5 star rating

## The formula
$$
\text{eco-score} = \frac{\text{sum property amenity eco-scores}}{\text{max score}} \times 5
$$
