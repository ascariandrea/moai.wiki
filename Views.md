## Views
Some enhanced view classes are provided.

* HorizontalListView
* PoweredImageView
* CirculaImage
* CircularButton
* PoweredViewPager



### PoweredImageView
This class helps to create image from url using Picasso library.

```java
String imageUrl = "http://placekitten.com/80/80/g"
PoweredImageView poweredImageview = new PoweredImageView(getContext());
poweredImageView.setImageUrl(imageUrl);
```
By default the Picasso cache system is enabled, but you can call a method for fetch new version of the image url.
```java
poweredImageView.setImageUrl(String imageUrl, boolean fromCache, Transformation transformation);
```

### CircularImage
This class extends the PoweredImageView but crop image with a round frame calculated on `layout_width` property.


### PoweredViewPager
An extension of `android.support.v4.view.ViewPager`

```java

private final int FRAGMENT_INDEX = 0;
private PoweredViewPager mPoweredViewPager;

mPoweredViewPager
	.addScrollableChildren(
		FRAGMENT_INDEX,
		R.id.horizontalListView,
		R.id.viewSwitcher
	);
```

