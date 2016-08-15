一个复杂的对象，往往包括多个部件，而创建这样的一个对象，可能不仅仅需要决定使用哪些部件，还可能包括部件的顺序，甚至个性化内容等。这种情况下，如果将对象的创建和展示（使用）都放在一起，不仅增大了理解的难度，也基本失去了可扩展性。

**例子：**
``` java
public class Car {

	private String brand;
	private String engine;
	private String tyre;
	private String color;

	public String getBrand() {
		return brand;
	}

	public void setBrand(String brand) {
		this.brand = brand;
	}

	public String getEngine() {
		return engine;
	}

	public void setEngine(String engine) {
		this.engine = engine;
	}

	public String getTyre() {
		return tyre;
	}

	public void setTyre(String tyre) {
		this.tyre = tyre;
	}

	public String getColor() {
		return color;
	}

	public void setColor(String color) {
		this.color = color;
	}
	

	@Override
	public String toString() {
		return "Car [brand=" + brand + ", engine=" + engine + ", tyre=" + tyre
				+ ", color=" + color + "]";
	}
}
```
**测试：**
``` java
@Test
public void test() {
	Car car = new Car();
	car.setBrand("奔驰");
	car.setColor("蓝色");
	car.setEngine("6A-6108");
	car.setTyre("215/70R15");
	System.out.println(car);
}
```
**运行结果：**
Car [brand=奔驰, engine=6A-6108, tyre=215/70R15, color=蓝色]

例子中创建一个汽车，需要设置型号，颜色等属性，如果现在想再创建另一辆汽车，就得用同样的语句再创建一遍。这样，一辆车的创建和展示都是由Car这个类来完成。

如果使用建造者模式的思想，将对象的创建和展示分离，则需要另一个类专门用来创建对象，我们将这个类命名为**CarBuilder**。

``` java
public class CarBuilder {

	private String brand;
	private String engine;
	private String tyre;
	private String color;

	public CarBuilder setBrand(String brand) {
		this.brand = brand;
		return this;
	}

	//其余set方法……
	
	public String getBrand() {
		return brand;
	}

	//其余get方法……

	public Car build() {
		return new Car(this);
	}
}
```
Car类增加一个构造函数
``` java
    //构造函数中传入已经约定好的建造者对象
    public Car(CarBuilder builder) {
		this.brand = builder.getBrand();
		this.engine = builder.getEngine();
		this.tyre = builder.getTyre();
		this.color = builder.getColor();
	}
```
**测试：**
``` java
@Test
public void test() {
	CarBuilder builder = new CarBuilder();
	Car car = builder.setBrand("奔驰").setColor("蓝色").setEngine("6A-6108").setTyre("215/70R15").build();
	System.out.println(car);
}
```

结果和上例一样，但是修改后，汽车内部组件的创建工作交给了`CarBuilder`完成，然后将组合好的建造者对象传入`Car`的构造函数中，完成汽车的创建。这样，我们创建一个`Car`对象，只需要关注`CarBuilder`类就可以了，看似代码变复杂了，其实逻辑变清楚了。