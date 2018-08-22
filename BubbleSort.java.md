









package starsoft.co.jp;

/*
 *冒泡排序<br>
 *author:Ma Cunfeng<br>
 *2018/08/13<br>
 */
public class BubbleSort {
   public static void main(String[] args) {	
	int[] array1 = new int[] {5,15,14,13,2,1,1,13,88,192,10};
        int[] array2 = new int[] {51,15,-14,13,-2,1,1,13,88,201,10};
        int[] array3 = new int[] {3,-15,14,-13,2,1,1,13,88,303,10};
        int[] array4 = new int[] {-5,15,-14,13,2,1,-1,13,88,404,10};
        bubbleSortFirst(array1);
        System.out.println("-----------------------------------");
        bubbleSortSecond(array2);
        System.out.println("-----------------------------------");
        bubbleSortThird(array3);
        System.out.println("-----------------------------------");
        bubbleSortForth(array4);
        System.out.println("-----------------------------------");
        bubbleSortFirst(null);

	}


    public static void bubbleSortFirst(int[] array) {

        //判断传入的数组是否为null，如果为null，不处理直接返回
        if(array == null) {
            System.out.println("Are you kidding me ?");
            return;
        }

        // 如果数组长度不大于1
        if (array.length <= 1) {
            System.out.println("没有必要调用方法进行排序");
            return;
        }

		int len = array.length;
		// 每次都是临近的两两比较，外层循环数组长度-1次
		for (int i = 0; i < len - 1; i++) {
			// 外围每循环结束一次，都筛选出一个最小值，此值不在下一次循环范围之内
            // 内层循环次数每次递减1
            for (int j = len - 1; j > i; j--) {
                if (array[j] < array[j-1]) {
                    
                    int tem = array[j];
                    array[j] = array[j-1];
                    array[j-1] = tem;
                }
            }

            System.out.print("第" + (i+1) + "次循环: " + " ");
            
            // 打印出每次循环的结果
            for(int k : array) {

                System.out.print(k + " ");
            } 
            System.out.print("\n");
		}
    
    }

   public static void bubbleSortForth(int[] array) {

        //判断传入的数组是否为null，如果为null，不处理直接返回
        if(array == null) {
            System.out.println("Are you kidding me ?");
            return;
        }

        // 如果数组长度不大于1
        if (array.length <= 1) {
            System.out.println("there is no need to sort");
            return;
        }

        int len = array.length;
        int num = 0;
        // 外层循环数组长度-1次
        for(int i = len -1; i > 0; i--) {
			// 外围每循环结束一次，都筛选出一个最小值，此值不在下一次循环范围之内
            // 内层循环次数每次递减1
            for (int j = len - 1; j > len - i -1; j--) {

                if (array[j-1] > array[j]) {

                    int temp = array[j-1];
                    array[j-1] = array[j];
                    array[j] = temp;
                }
            }
            num++;
            System.out.print("第" + num + "次循环: " + " ");
            
            for(int k : array) {

                System.out.print(k + " ");
                 
            } 
            System.out.print("\n");
        }
   } 

      public static void bubbleSortThird(int[] array) {

        //判断传入的数组是否为null，如果为null，不处理直接返回
        if(array == null) {
            System.out.println("Are you kidding me ?");
            return;
        }
        // 如果数组长度不大于1
        if (array.length <= 1) {
            System.out.println("没有必要调用方法进行排序");
            return;
        }

		int len = array.length;
		// 每次都是临近的两两比较，外层循环数组长度-1次
		for (int i = 0; i < len - 1; i++) {
			// 外围每循环结束一次，都筛选出一个最小值，此值不在下一次循环范围之内
            // 内层循环每次递减1，从小到大顺序排列，所以先筛选出
            for (int j = 0; j < len - i - 1; j++) {
                if (array[j+1] < array[j]) {
                    int tem = array[j];
                    array[j] = array[j+1];
                    array[j+1] = tem;
                }
            }

            System.out.print("第" + (i+1) + "次循环: " + " ");
            
            for(int k : array) {

                System.out.print(k + " ");
                 
            } 
            System.out.print("\n");
		}
    }

   public static void bubbleSortSecond(int[] array) {

        //判断传入的数组是否为null，如果为null，不处理直接返回
        if(array == null) {
            System.out.println("Are you kidding me ?");
            return;
        }
        // 如果数组长度不大于1
        if (array.length <= 1) {
            System.out.println("there is no need to sort");
            return;
        }

        int len = array.length;
        int num = 0;
        for(int i = len -1; i > 0; i--) {
			// 外围每循环结束一次，都筛选出一个最小值，此值不在下一次循环范围之内
           // 内层循环次数每次递减1
            for (int j = 0; j < i; j++) {

                if (array[j+1] < array[j]) {

                    int temp = array[j+1];
                    array[j+1] = array[j];
                    array[j] = temp;
                }
            }
            num++;
            System.out.print("第" + num + "次循环: " + " ");
            
            for(int k : array) {

                System.out.print(k + " ");
                 
            } 
            System.out.print("\n");
        }
   } 
}
