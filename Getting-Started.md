## Add CleanMVP to your project

From the [release page](https://github.com/maxblumental/CleanMVPBoilerplate/releases) you can download the latest Android archive (`cleanmvp-x.y.z.aar` file) of the framework.

Put the Android archive to your application module's `libs/` directory and make sure that your module level `build.gradle` can find and compile it:

    dependencies {
      //...
      compile(name:'cleanmvp-x.y.z', ext:'aar')
    }
    repositories{
      flatDir{
        dirs 'libs'
      }
    }

To make sure that everything is done right you can try to import `com.maxblumental.cleanmvp.view.ActivityView` interface.

## Presentation layer overview

### Implementation of an Activity

1) Write an interface describing what the activity does as a view. The interface must extend `ActivityView`:        

    public interface MyActivityView extends ActivityView {
        //...
    }

2) Write a presenter for the activity. The presenter must extend `BaseActivityPresenter` which is parametrised with the activity's interface:

    public class MyPresenter extends BaseActivityPresenter<MyActivityView> {
        //...
    }

3) Write the activity itself:

    public class MyActivity extends BaseActivity<MyPresenter> implements MyActivityView {
        //...
    }

### Implementation of a Fragment

It's very similar to the case of activity. The only difference is that now you have to parametrise `BaseFragment` and `BaseFragmentPresenter` with the hosting activity's interface:

1) 

    public interface MyFragmentView extends FragmentView<MyActivityView> {
        //...
    }

2) 

    public class MyFragmentPresenter extends BaseFragmentPresenter<MyFragmentView, MyActivityView> {
        //...
    }

3) 

    public class MyFragment extends BaseFragment<MyFragmentPresenter, MyActivityView> implements MyFragmentView {
        //...
    }