## Introduction
In this guide we'll go through how you can customize and configure your phase term set.

### Local Custom Properties
Go to _Verktøy for behandling av termlager_ or _Term Store Management Tool_.

Find your phase term set. If you've installed the standard PP in Norwegian, you'll find it in the group _Prosjektportalen_.

When you click on one of the phase terms, a tab _Egendefinerte egenskaper_ will be available. Click and you'll see _Delte egenskaper_ and _Lokale egenskaper_. 

_Lokale egenskaper_ is the one we're looking for. 

For the phase we've selected in the image below, _Ingen fase_, we've set `ShowOnFrontpage` to `false`. This means the phase term won't be shown in the webpart on the frontpage (but it will still be selectable for documents, tasks, phase checlist items etc.)

![How-to-configure-the-phase-term-set-01.PNG](./How-to-configure-the-phase-term-set-01.PNG)

## Configure order
Select your phase term set and a new tab will be available - _Egendefinert sortering_.

Select _Bruk egendefinert sorteringsrekkefølge_ and you can decide your own order.

![How-to-configure-the-phase-term-set-04.PNG](./How-to-configure-the-phase-term-set-04.PNG)

## Show/hide phase text
You might like a more minimalistic phase webpart? It's possible to hide the phase text and only show the shortname (or phase letter).

![How-to-configure-the-phase-term-set-02.PNG](./How-to-configure-the-phase-term-set-02.PNG)

Set `ShowPhaseText` to `false` and the phase text will be hidden for that phase.

## Configure subtext for phases
It's possible to show a subtitle or subtext connected to a phase for the phase webpart.

![How-to-configure-the-phase-term-set-05.PNG](./How-to-configure-the-phase-term-set-05.PNG)

Set `PhaseSubText` to a value and the sub text will be displayed for that phase as shown in the image below.

![How-to-configure-the-phase-term-set-06.PNG](./How-to-configure-the-phase-term-set-06.PNG)

## Configure phase letter
As default the phase shortname will be the first letter of the phase.
- K - Konsept 
- G - Gjennomføre
- A - Avslutte

etc etc.

If you want a more descriptive shortname you can set the property `PhaseLetter`. 


## Configure a gate
The required property for a gate is `PhaseType` that must be set to `Gate`, but it's also recommended to set `PhaseLetter`. 

See below for an example:

![How-to-configure-the-phase-term-set-03.PNG](./How-to-configure-the-phase-term-set-03.PNG)


## Set a phase to incremental
To set a phase as incremental/repeatable, set `IsIncremental` to `true`.