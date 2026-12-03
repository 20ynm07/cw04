# lab_688C7E09 : Range of the data types
#include<stdio.h>
#include<limits.h>

int unsigned_char_max()
{
  return UCHAR_MAX;
}

int signed_char_min()
{
  return SCHAR_MIN;
}

int signed_char_min()
{
  returnSCHAR_MAX;
}

int unsigned_int_max()
{
  return UINT_MAX;
}

int signed_int_min()
{
  return INT_MIN;
}

int signed_int _max()
{
  return INT_MAX;
}

int unsigned_short_max()
{
  return USHRT_MAX;
}

int signed_shrot_min()
{
  return SHRAT_MIN;
}

int signed_shrot_max()
{
  return SHRAT_MAX;
}

int main(void)
{
  printf("################ CHAR ################\n");
  printf("Number of bits in char:8\n");
  printf("unsigned char max:%d\n", unsigned_char_max());
  printf("signed char min:%d\n", signed_char_min());
  printf("signed char max:%d\n", signed_char_max());
  printf("\n");

  printf("################ INT ################\n");
  printf("unsigned int max:%u\n", unsigned_int_max());
  printf("signed int min:%d\n", signed_int_min());
  printf("signed int max:%d\n", signed_int_max());
  printf("\n");

  printf("################ SHORT INT ################\n");
  printf("unsigned short int max:%u\n",unsigned_int_max());
  printf("signed short int min:%d\n",signed_short_min());
  printf("signed short int max:%d\n",signed_short_max());

  return 0;
}
