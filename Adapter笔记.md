## 定义
适配器模式的定义
> Convert the interface of a class into another interface clients expect.Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.

将一个类的接口变换成客户端所期待的另一种接口，从而使原本因接口不匹配而无法在一起工作的两个类能够在一起工作。

## 理解
适配器模式也叫包装模式，通俗点讲，就是客户端现在能直接调用类T(Target)中的方法，现在想要使用类A(Adaptee)中的方法，可是类B提供的方法不能直接拿来用（至于为什么不能直接用，可能有多种原因），现在提供一个中间包装类C(Adapter)，将类A中的方法进行包装（包装的方式也不止一种），或者叫适配，适配完毕后，客户端就可以像使用类T中的方法一样使用类A中的方法。Bingo！

## 栗子
下面的栗子来自《设计模式之禅2》。

>   2004年我带了一个项目，做一个人力资源管理项目，该项目是我们总公司发起的，公司一共有700多号人。这个项目还是比较简单的，分为三大模块：人员信息管理、薪酬管理、职位管理。当时开发时业务人员明确指明：人员信息管理的对象是所有员工的所有信息，所有的员工指的是在职的员工，其他的离职的、退休的暂不考虑。

为了遵循依赖倒置原则和里氏替换原则，设计一个`IUserInfo`接口，所有的员工信息类都实现这个接口，在职员工的信息用`UserInfo`类表示，也许以后会有其它的类继承这个接口。客户端调用也很简单。代码如下：
IUserInfo
定义了多个方法，用来获取员工的各类信息
``` java
public interface IUserInfo {

	/**
	 * 获取姓名
	 * @return String
	 */
	public String getUserName();
	
	/**
	 * 获取年龄
	 * @return int
	 */
	public int getUserAge();
	
	/**
	 * 获取手机号
	 * @return String
	 */
	public String getUserPhone();
	
	/**
	 * 获取工资
	 * @return Float
	 */
	public Float getUserSalary();
	
	/**
	 * 获取地址
	 * @return String
	 */
	public String getUserAddress();
}
```

UserInfo
实现接口，这里提供了一个构造函数方便创建，实际创建对象可能有其它方式
``` java
public class UserInfo implements IUserInfo {

	private String name;
	private int age;
	private String phone;
	private Float salary;
	private String address;
	
	public UserInfo(String name, int age, String phone, Float salary, String address) {
		super();
		this.name = name;
		this.age = age;
		this.phone = phone;
		this.salary = salary;
		this.address = address;
	}

	@Override
	public String getUserName() {
		return name;
	}
    //...get方法
}
```

App
客户端调用
``` java
@Test
public void test() {
	IUserInfo innerUser = new UserInfo("小明", 22, "158xxxx5435",
			(float) 10000.00, "xxx");
	System.out.println("员工姓名：" + innerUser.getUserName());
	System.out.println("员工电话：" + innerUser.getUserPhone());
}
```
**运行结果：**
员工姓名：小明
员工电话：158xxxx5435

好了，任务完成了，到目前为止还没有使用适配器模式，等需求变化吧。为什么呢？**因为适配器模式的最佳使用场景就是适应变化。**在开始设计系统时，不需要也不应该考虑使用适配器模式，而在系统已经投入运行后，出现了新的需求或者扩展。如果想要使用之前的接口但既不符合现在的需求，又不能直接进行修改时，适配器模式就可以发挥作用了。

需求变动如下：
> 这个项目是2004年年底投产的，运行到2005年年底还是比较平稳的，中间修修补补也很正常，2005年年底不知道是哪股风吹的，很多公司开始使用借聘人员的方式引进人员，我们公司也不例外，从一个劳动资源公司借用了一大批的低技术、低工资的人员，分配到各个子公司，总共有将近200人，然后人力资源部就找我们部门老大谈判，说要增加一个功能：借用人员管理，老大一看有钱赚呀，一拍大腿，做！

外界公司提供的员工信息接口和现存的接口不一样，他们的接口可能是这样的
IOutUser
``` java
public interface IOuterUser {

	/**
	 * 获取员工的基本信息
	 * @return Map<String,Object>
	 */
	public Map<String, Object> getUserBaseInfo();
	
	/**
	 * 获取员工的工作信息
	 * @return Map<String,Object>
	 */
	public Map<String, Object> getUserOfficeInfo();
	
	/**
	 * 获取员工的家庭信息
	 * @return Map<String,Object>
	 */
	public Map<String, Object> getUserHomeInfo();
}
```

OutUser
为了方便展示，直接将信息写到方法里了，实际使用应该是需要先获取再使用。
``` java
public class OuterUser implements IOuterUser {

	@Override
	public Map<String, Object> getUserBaseInfo() {
		HashMap<String, Object> baseInfoMap = new HashMap<String, Object>();
		baseInfoMap.put("name", "小红");
		baseInfoMap.put("age", 20);
		return baseInfoMap;
	}

	@Override
	public Map<String, Object> getUserOfficeInfo() {
		HashMap<String, Object> officeInfoMap = new HashMap<String, Object>();
		officeInfoMap.put("salary", 6000.00);
		officeInfoMap.put("position", "程序员");
		return officeInfoMap;
	}

	@Override
	public Map<String, Object> getUserHomeInfo() {
		HashMap<String, Object> homeInfoMap = new HashMap<String, Object>();
		homeInfoMap.put("address", "yyy");
		homeInfoMap.put("phone", "159xxxx1832");
		return homeInfoMap;
	}

}
```
很明显可以看出来，`IOutUser`接口提供的方法与已存在的接口不一样，而且他们的接口也没毛病，现在想用使用他们的接口，我们需要设计一个适配器类。