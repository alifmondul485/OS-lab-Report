#! /bin/bash

check_prime() {
    read -p "Enter number: " n

  
 then echo "Not Prime"
        return
    fi
 do if (( n % i == 0 ));
 then echo "Not Prime"
            return
        fi
    done
}
check_leap() {
    read -p "Enter year: " y

   
 then echo "Leap Year"
    else
        echo "Not Leap Year"
    fi
}
sum_series() {
    read -p "Enter n: " n
    sum=0
 do  ((sum+=i))
    done
 echo "Sum = $sum"
}
echo "1. Check Prime"
echo "2. Check Leap Year"
echo "3. Sum of Series (1 to n)"
echo "4. Exit"
read -p "Enter choice: " ch

case $ch in
    1) check_prime ;;
    2) check_leap ;;
    3) sum_series ;;
    4) exit ;;
    *) echo "Invalid Choice" ;;
esac
