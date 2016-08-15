This page intends to disambiguate certain terms whose meaning can be obscure and arguable.
***

__Presentation layer__ - views and presenters.

__View__ - a fragment or an activity. A view must not contain any code which does not directly relate to Android UI. A view does **not** have a reference to its according presenter.

__Presenter__ - an entity listening to a single view for UI events. In response to these events it does two things. On the hand it launches appropriate business logic scenarios (with the help of *interactors*). On the other hand a presenter controls the corresponding view and tells it what to do (e.g. show a progress bar, a toast message, etc.).