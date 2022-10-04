Testing permalinks

https://github.com/mbilotta/julia/blob/700e28367e60bb87b2955de21e91228f2c6876d6/src/main/java/org/altervista/mbilotta/julia/NumberFactory.java#L27-L43

[test](https://github.com/mbilotta/julia/blob/700e28367e60bb87b2955de21e91228f2c6876d6/src/main/java/org/altervista/mbilotta/julia/NumberFactory.java#L27-L43)

`test`

```java,caption="suca"
public interface NumberFactory {


	Real zero();
	Real one();
	Real pi();
	Real e();
	Complex i();


	Real valueOf(int i);
	Real valueOf(String s);
	Real valueOf(Decimal decimal);


	Complex valueOf(int real, int imag);
	Complex valueOf(Decimal real, Decimal imag);
	Complex valueOf(Real real, Real imag);


}
```
example